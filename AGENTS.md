# How to Build Web File Keyboard

HarmonyOS smart watch codelab for ArkWeb interaction callbacks around a local HTML form (`rawfile/upload_demo.html`, loaded with `loadData` under a base origin). It covers five lab sections reachable from a menu or a guided demo: a file input answered by `onShowFileSelector` with two bundled sample images (`FileSelectorParam` read, `FileSelectorResult.handleFileList` with `file://` URIs), a custom wearable keyboard for fields marked `data-keyboard="wearable"` (`onInterceptKeyboardAttach`, `WebKeyboardController` insert, delete, done), a native context menu with copy, copy image, select all and find on page (`WebContextMenuParam`, `WebContextMenuResult`, `searchAllAsync`), a cookie set and read through `WebCookieManager`, and a form POST intercepted locally followed by a refresh that triggers `onDataResubmitted` (`DataResubmissionHandler` resend or cancel). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with overlay panels, MVVM (`@Observed` state + view model) |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | ArkWeb (`webview`, `Web` component callbacks), IME Kit (`inputMethodEngine.ENTER_KEY_TYPE_DONE`), Core File Kit (`fileIo`, `fileUri`), ArkTS (`util.TextDecoder`), Ability Kit, Basic Services Kit |
| Permissions | None (the POST is answered by `onInterceptRequest`, nothing goes to the network) |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Web` component and all callbacks, section menu, file picker, custom keyboard builder, context menu and resubmission panels |
| `entry/src/main/ets/viewmodel/WebInteractionViewModel.ets` | `WebviewController`, cookie setup, local form loading, request interception, file selection, keyboard, context actions, resubmission, `dispose()` |
| `entry/src/main/ets/model/WebInteractionState.ets` | `@Observed` UI state and the `ContextAction`, `DemoPhotoChoice`, `LabSection` enums |
| `entry/src/main/resources/rawfile/upload_demo.html` | The web form: file input, keyboard fields, context menu targets, POST form; section element ids used by `scrollToSection` |
| `entry/src/main/resources/rawfile/sample_sky.svg`, `sample_leaf.svg` | Demo photos copied to `cacheDir` and returned to the file input |

## Before it runs

- `DEMO_ORIGIN` in `WebInteractionViewModel.ets` is the placeholder `'xxxxxx'` ("Add your url"). Set it to an origin such as `https://example.com`: it is the `loadData` base URL, the cookie URL for `WebCookieManager.configCookieSync`, and the prefix of `SUBMIT_URL` (`<origin>/submit`) that `interceptRequest` answers with a local HTML page. The cookie and POST steps fail without it.

## How the web interaction works

- `onControllerAttached` runs once: cookie, sample photos, then `loadData` of the raw HTML; `onPageEnd` marks the page ready and detects the POST result page by URL.
- The custom keyboard replaces the system one only for inputs with `data-keyboard="wearable"`; other fields keep `useSystemKeyboard: true`.
- Pending `FileSelectorResult`, `WebContextMenuResult` and `DataResubmissionHandler` objects must be answered or canceled (see `cancelPendingFileSelection`, `closePreviousContextMenu`, `resolveResubmission`), or the web page waits forever. `dispose()` cleans them up.
- `fileAccess(false)` stays off; photos reach the page only through the file selector result.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (SDK 6.1.1(24)).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized (the current title still has a lowercase "to").
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
