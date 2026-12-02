# Handoff: WebView-local IDE actions + Markdown preview/diff

## Контекст
Репозиторий `intellij-webview`. Перед началом прочитать `AGENTS.md`, `docs/guides/WebView-UI-Authoring-Guide.md` и `docs/interop/WebView-Focus-Tab-Interop.md`. Последний — образец interop-фичи.

Нужен общий механизм. Страница WebView объявляет, какие IDE-экшены она обрабатывает сама (по IDE action id: `NextDiff`, `PreviousDiff`, `EditSource`), и держит их enabled-состояние. Хоткеи берутся из активного keymap IJ, свои коды клавиш не хардкодим. Если страница экшен не обрабатывает (disabled или handler вернул `false`), срабатывает обычный глобальный IDE-экшен. Для F7 на краю файла это даёт штатный cross-file переход «press again → next file».

Первый потребитель — Markdown preview (F4) и rendered Markdown diff (F4, F7/Shift+F7).

## Что уже есть (проверено)
- **Windows.** `WebViewShortcutRouter.isShortcutCandidate` (`WebViewShortcutRouting.kt`) считает все `F1..F24` и `Esc` IDE-акселераторами. `WinWebViewShortcutInterop.handleAcceleratorKeyPressed` постит синтетический `KeyEvent` в AWT `systemEventQueue` и съедает клавишу в браузере (`args.SetHandled(true)` в `native/WinWebView2Bridge/src/lib.rs`). Страница F-клавиши не видит, но до `IdeKeyEventDispatcher` они доходят.
- **macOS.** `MacWebViewEngine` роутит через роутер только голые Shift/Ctrl, F-клавиши идут по пути AppKit/WKWebView. Доходят ли они до `IdeKeyEventDispatcher` при фокусе в WebView — проверить.
- **Linux WebKitGTK.** Экспериментальный backend без интерактивного ввода. Вне задачи.
- **Swing focus owner.** Пока фокус внутри страницы, им остаётся `SwingWebViewHostPanel` (`src/io/github/nerzhulart/webview/impl/SwingWebViewHostPanel.kt`, `JPanel`, `KeyboardAwareFocusOwner`, `requestSwingFocusForWebViewActivation`). Поэтому локальные shortcut'ы, зарегистрированные на хост-панели, участвуют в `IdeKeyEventDispatcher`.
- **Образец interop.**
  - Kotlin: `impl/engine/WebViewFocusApi.kt` (`WebViewFocusPageApi : WebViewCallable`, `WebViewFocusHostApi : WebViewImplementable`, `WebViewApiId.of("webview.focus")`) и `impl/engine/WebViewFocusInterop.kt` (`registerWebViewFocusExitHandler`).
  - Подключение: `impl/engine/WebViewRuntime.kt`, около строк 145–170 (`installThemeBridge`, `createHostComponent`, `registerWebViewFocusExitHandler(host)`, создание `WebViewSession`).
  - TS: `webview-src/packages/api/src/focus.ts`, `packages/api/src/index.ts`, `packages/impl/src/focusInterop.ts`, `packages/react-controls/src/focus/index.ts`.
  - Testkit-заглушки host-методов: `webview-src/packages/testkit/src/core.ts` (~строка 356) и `packages/testkit/src/browserScript.ts` (~строка 204).
- **Markdown.**
  - `markdown-preview/src/.../preview/WebViewMarkdownPreviewPanel.kt`: `rootComponent`, `scrollToLine`, `updateMarkdown`, `previewScrolled`.
  - `.../preview/MarkdownPreviewPageApi.kt`: `MarkdownPreviewHostApi`.
  - `.../preview/diff/MarkdownDiffPreviewController.kt`: скрытые текстовые редакторы, `fragments`, `onEditorCaretMoved`, `createPreview`, `install`.
  - `.../preview/diff/MarkdownDiffScrollSynchronizer.kt`: `transferLine`.
  - Страница: `markdown-preview/webview-src/views/markdown-preview/src/main.tsx`, `markdownSourcePositions.ts`, `markdownPreviewMock.ts`.
  - Тесты: `markdown-preview/webview-src/test/markdown-preview/markdown-preview.browser.test.ts`.
  - Документация: `docs/guides/Markdown-Diff-Rendered-Preview.md`.
- **Платформа.**
  - `DiffDifferenceNavigationAction` берёт `DiffDataKeys.PREV_NEXT_DIFFERENCE_ITERABLE`. Если `canGoNext() == false`, использует `CROSS_FILE_PREV_NEXT_DIFFERENCE_ITERABLE` от `DiffRequestProcessor`: первое нажатие показывает хинт, второе открывает следующий файл.
  - Хинт рисуется по `DiffDataKeys.CURRENT_EDITOR`, иначе над content panel.

## Архитектура (решено, не переобсуждать)
1. Страница объявляет экшены через SDK. Хост заранее ничего о них не знает.
2. Хост держит зеркало состояния. На `SwingWebViewHostPanel` регистрируется по одному локальному wrapper-`AnAction` на каждый объявленный id. Shortcut'ы берутся из активного keymap для этого id, с подпиской на смену keymap. `update()` читает enabled из зеркала синхронно, `ActionUpdateThread.EDT`.
3. Fallback достаётся бесплатно: disabled wrapper отбрасывается, и `IdeKeyEventDispatcher` идёт дальше, к глобальному экшену с тем же shortcut.
4. Устаревшее состояние. `actionPerformed` шлёт странице `perform(actionId)`. Если handler вернул `false`, страница шлёт хосту `fallback(actionId)`. Хост выполняет глобальный экшен через `ActionManager.getInstance().tryToExecute(ActionManager.getAction(id), null, host, "WebViewFallback", true)`.
5. Native-ядро не меняется. Windows F-key routing и macOS key path не трогаем. Если на macOS F-клавиши не доходят до dispatcher, записать это в документацию как known limitation; чинить не в этой задаче.

```mermaid
flowchart TD
    Page[Page: registerWebViewAction] -->|stateChanged snapshot| Host[WebViewLocalActions on SwingWebViewHostPanel]
    Key[F7 in WebView] --> Disp[IdeKeyEventDispatcher]
    Disp -->|wrapper enabled| Host
    Host -->|perform| Page
    Disp -->|wrapper disabled| Global[Global NextDiff / EditSource]
    Page -->|fallback| Global
```

## Контракты
Kotlin: новый `src/io/github/nerzhulart/webview/impl/engine/WebViewActionsApi.kt`, по образцу `WebViewFocusApi.kt`, `@ApiStatus.Internal`, namespace `webview.actions`.
```kotlin
@Serializable data class WebViewActionState(val actionId: String, val enabled: Boolean)
@Serializable data class WebViewActionsSnapshot(val actions: List<WebViewActionState>) // full snapshot each time
@Serializable data class WebViewActionInvocation(val actionId: String)

interface WebViewActionsHostApi : WebViewImplementable {   // page -> host
  fun stateChanged(params: WebViewActionsSnapshot)
  fun fallback(params: WebViewActionInvocation)
  companion object { val ID: WebViewApiId<WebViewActionsHostApi> = WebViewApiId.of("webview.actions") }
}
interface WebViewActionsPageApi : WebViewCallable {        // host -> page
  fun perform(params: WebViewActionInvocation)
  companion object { val ID: WebViewApiId<WebViewActionsPageApi> = WebViewApiId.of("webview.actions") }
}
```
TS: публичный API в `@nerzhulart/intellij-webview-sdk`, новый `webview-src/packages/api/src/actions.ts` с экспортом из `index.ts`. Bridge-часть — по образцу focus/theme.
```ts
export interface WebViewActionHandler {
  enabled?: boolean                      // default true
  perform(): boolean | void | Promise<boolean | void>  // false => fallback to IDE
}
export interface WebViewActionHandle {
  setEnabled(enabled: boolean): void     // debounced/coalesced snapshot push
  dispose(): void
}
export function registerWebViewAction(actionId: string, handler: WebViewActionHandler): WebViewActionHandle
```
Опционально — хук `useWebViewAction(actionId, handler, enabled)` в `packages/react-controls`.

## Требования к ядру
- Новый `impl/engine/WebViewActionsInterop.kt` с `WebViewInterop.installWebViewActions(host: SwingWebViewHostPanel, scope)`. Вызывать из `WebViewRuntime.kt` рядом с `registerWebViewFocusExitHandler(host)`.
- Локальные wrapper'ы:
  - текст и иконка — через `ActionUtil.copyFrom`;
  - shortcut'ы — `registerCustomShortcutSet(CustomShortcutSet(*activeKeymap.getShortcuts(id)), host)`;
  - перерегистрация на `KeymapManagerListener` и при изменениях keymap;
  - при `stateChanged` wrapper'ы добавляются и удаляются по diff'у;
  - при закрытии scope или перезагрузке страницы снимается всё. На перезагрузке зеркало сбрасывается в пустое — новая страница пришлёт свой snapshot.
- Проверить `SwingWebViewHostPanel.skipKeyEventDispatcher` и edit-shortcut policy: события для объявленных экшенов не должны обходить `IdeKeyEventDispatcher`.
- Неизвестный action id (нет в `ActionManager`): warn в лог, wrapper не создаётся.
- Диагностика с префиксом `[wvi-actions]`, как у `[wvi-focus]`.
- В фиче-коде не использовать raw `WebViewMessageBus`, raw method strings и `window.__WVI__`, только typed `WebViewApi*`.

## Testkit
- В `packages/testkit/src/core.ts` и `browserScript.ts`:
  - заглушки `webview.actions/stateChanged` и `webview.actions/fallback`, которые сохраняют последнее состояние;
  - helper `window.__WVI_MOCK__.performAction(id)`, вызывающий page `perform`, и чтение текущего snapshot;
  - все вызовы попадают в `window.__WVI_MOCK__.calls`.
- После изменений testkit запустить `bun install` в потребляющих `webview-src` (`demo/webview-src`, `markdown-preview/webview-src`). `node_modules` не коммитить.

## Перевод Markdown на механизм
- **Позиция на странице.**
  - Текущая строка — последний кликнутый блок с `data-sourcepos`, иначе верхний видимый блок после скролла.
  - Клик ловится делегированным `click` на `#content`. Ссылки, кнопки, inputs и floating-контролы игнорируются.
  - Хелпер `sourceLineOfElement` экспортировать из `markdownSourcePositions.ts`.
- **`EditSource` (F4), оба режима.**
  - Страница регистрирует экшен, enabled при наличии строки.
  - `perform` вызывает новый метод host API `navigateToSource({ line })` (0-based) в `MarkdownPreviewHostApi`. Добавить тип в `main.tsx` и no-op в `markdownPreviewMock.ts`.
  - В `WebViewMarkdownPreviewPanel` добавить `@ApiStatus.Internal var sourceNavigator: ((line: Int) -> Unit)?`. По умолчанию — `OpenFileDescriptor(project, file, line, 0)`.
  - Diff-контроллер подставляет навигацию к `side.content.getNavigatable(LineCol(line))`, с fallback на противоположную сторону через `MarkdownDiffScrollSynchronizer.transferLine`.
- **`NextDiff` / `PreviousDiff`, только diff-режим.**
  - Странице нужен флаг diff-режима и change-блоки. Взять их из page-модели, которая рендерит change markers.
  - Страница регистрирует оба экшена.
  - Enabled — есть ли change-блок ниже или выше текущей позиции.
  - `perform` скроллит к блоку и обновляет текущую позицию. Строку сообщает хосту (существующий `previewScrolled` или явный метод), чтобы вторая сторона синхронизировалась существующим механизмом. Если блока нет — возвращает `false`.
  - Семантика как у `PrevNextDifferenceIterableBase`: Next — первый блок, начинающийся строго ниже текущей строки.
- **Корректный cross-file fallback.** Обёртка стороны в `MarkdownDiffPreviewController.createPreview` становится `UiDataProvider` и отдаёт:
  - `PREV_NEXT_DIFFERENCE_ITERABLE` с `canGoNext/canGoPrev = false`. Внутрифайловую навигацию из превью делает страница; без этого глобальный `NextDiff` пошёл бы по каретке скрытого редактора;
  - `setNull(DiffDataKeys.CURRENT_EDITOR)` и `setNull(DiffDataKeys.CURRENT_CHANGE_RANGE)`, чтобы хинт «press again» показывался над diff-панелью.
- **Каретка скрытого редактора.** После page-навигации по F7 переставить каретку редактора стороны на начало блока, чтобы стрелки тулбара продолжали с той же позиции. Не допустить зацикливания с `onEditorCaretMoved`: если строка та же, ничего не делать.
- **Файл добавлен или удалён целиком.** Блоков нет, оба экшена disabled, F7 сразу уходит в cross-file.

## Документация
- Новый `docs/interop/WebView-Actions-Interop.md`: поведение, API, fallback, диагностика, ограничения (macOS F-keys, если подтвердится; Windows не отдаёт F-клавиши странице).
- Короткий раздел в `docs/guides/WebView-UI-Authoring-Guide.md`.
- Раздел о клавиатуре в `docs/guides/Markdown-Diff-Rendered-Preview.md`.

## Вне задачи
- Правки `WebViewShortcutRouter`, `WinWebViewShortcutInterop`, `MacWebViewEngine`, native bridges.
- Произвольные page-defined keystrokes без IDE action id.
- Контекстные меню и прочие экшены.

## Порядок работы
1. **Ядро:** Kotlin API и interop, wrapper'ы на хосте, подключение в `WebViewRuntime`. Unit-тест на diff snapshot → набор wrapper'ов и на enabled в `update()`, насколько позволяет инфраструктура в `tests/`.
2. **SDK и testkit:** `registerWebViewAction`, хук, заглушки и `performAction`. Smoke в `demo/webview-src` желателен, но не обязателен.
3. **Markdown preview:** позиция и `EditSource`, Playwright-сценарии.
4. **Markdown diff:** `NextDiff`/`PreviousDiff`, `UiDataProvider` на обёртке, синхронизация каретки, документация.

## Проверка
- `./gradlew test` или модульные тесты затронутых модулей, включая `:markdown-preview:test`.
- `bun run typecheck` и `bun run test:browser` в `webview-src`, `demo/webview-src` и `markdown-preview/webview-src`.
- Playwright (`markdown-preview.browser.test.ts`):
  - клик по абзацу → snapshot `stateChanged` содержит `EditSource` enabled;
  - `performAction("EditSource")` → вызов `navigateToSource` с ожидаемой 0-based строкой;
  - клик по ссылке или кнопке TOC позицию не меняет;
  - в diff-моке `performAction("NextDiff")` скроллит к следующему блоку; на последнем блоке уходит `fallback`, а `NextDiff` становится disabled.
- Ручная проверка в IDE (Windows и macOS):
  - F4 и F7/Shift+F7 работают при фокусе в превью;
  - на краю показывается хинт, затем открывается следующий файл;
  - изменение keymap для `NextDiff` подхватывается без перезапуска.
