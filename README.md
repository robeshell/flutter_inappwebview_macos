# flutter\_inappwebview\_macos

> **Fork / 本地补丁说明（kaijuan 维护版）**
>
> 本仓库是 [`flutter_inappwebview_macos`](https://pub.dev/packages/flutter_inappwebview_macos)
> 的 fork，由「开卷」App 维护。上游项目已长期无发布（截至本 fork 基线约一年未更新），
> 因此 macOS 端的已知缺陷由本 fork 直接修补。
>
> **上游基线**：`1.2.0-beta.3`（对应 `flutter_inappwebview 6.2.0-beta.3`）
>
> **本地改动清单**：
>
> 1. **`clearFocus()` 修复**（`macos/.../InAppWebView/InAppWebView.swift`）
>    - 上游实现：`window.makeFirstResponder(nil)` —— 无条件把窗口 first responder 置空。
>    - 问题：在"WebView + Flutter TextField 混用"的场景（Flutter 输入框叠在 WebView 之上）
>      下，TextField 聚焦期间调用它会掐断 macOS 键盘输入——Flutter 引擎要求文本输入激活时
>      first responder 必须是 `TextInputPlugin`，被置空后光标仍在但打不出字
>      （flutter/flutter#134906）。
>    - 本 fork：改为只在 **WebView 自己（或其子视图）持有 first responder** 时，才沿
>      superview 链把焦点还给 `FlutterView`；否则不做任何事，绝不抢
>      `TextInputPlugin` 的焦点。
> 2. **部署目标**（`macos/.../Package.swift`）：macOS 最低版本 `10.14` → `10.15`。
>
> **未包含的上游模块**：相对上游 `1.2.0-beta.3`，本 fork 未包含
> `PullToRefresh` / `SafariViewController` 两个模块（fork 精简，kaijuan 未使用）。
>
> **配套约定（在 kaijuan 侧，不在本仓库）**：Flutter 调用 `clearFocus()` 的时序为
> **先 `requestFocus`（建立 TextField 焦点，引擎 attach TextInputPlugin）再
> `clearPlatformFocus`**，避免在 TextField 聚焦稳定后清焦点。

---

The Apple macOS WKWebView implementation of [`flutter_inappwebview`](https://pub.dev/packages/flutter_inappwebview).

## Usage

This package is [endorsed](https://flutter.dev/docs/development/packages-and-plugins/developing-packages#endorsed-federated-plugin),
which means you can simply use `flutter_inappwebview`
normally. This package will be automatically included in your app when you do,
so you do not need to add it to your `pubspec.yaml`.

However, if you `import` this package to use any of its APIs directly, you
should add it to your `pubspec.yaml` as usual.
