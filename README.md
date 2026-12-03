# Let-Me-Touch

Per-app bypass for obscured touch filtering (`FLAG_WINDOW_IS_OBSCURED`) on LSPosed / 按 App 精确放行被遮挡的触摸事件的 LSPosed 模块。

> ⚠️ **This module disables a security protection.** It stops selected apps from telling whether a tap came from a malicious overlay. Only enable it for apps you trust. See [Security](#security).
>
> ⚠️ **本模块会关闭安全防护。** 它会让所选 App 无法识别点击是否来自恶意悬浮窗。请只对你信任的 App 开启，详见[安全](#security)。

- **Author / 作者**: [H1DDENADM1N](https://github.com/H1DDENADM1N)
- **Source / 源码**: https://github.com/H1DDENADM1N/Let-Me-Touch
- **Latest release / 最新版本**: https://github.com/H1DDENADM1N/Let-Me-Touch/releases/latest

## What it does

Since API 11, Android marks touches covered by another app's visible window with `FLAG_WINDOW_IS_OBSCURED`, and a protected view drops the event. The result: with a floating window on screen (lyrics, translator, screen recorder, floating ball…), one specific app stops responding to taps, and works again as soon as the overlay is closed.

Let-Me-Touch makes that decision return `true` **only inside the app processes you select**. Nothing is sent from the overlay, and the event still reaches the app.

## Requirements

- Root + LSPosed (libxposed API 102)
- Android 8.1+ (API 27+); built with target SDK 36
- The module itself is not a standalone app: install the APK, enable it in LSPosed, then select the target apps in its scope.

## Usage

1. Install the APK and enable the module in LSPosed.
2. Open Let-Me-Touch and read the safety warning on the first screen.
3. Turn on the main switch (off by default) and add apps to the whitelist (empty by default).
4. Tap "Sync selected apps to LSPosed scope" and confirm in LSPosed.
5. Restart each newly added target app.

After that, toggles, whitelist and mode changes take effect within about 2 seconds. Apps newly added to scope need a restart.

## Modes

| Mode | Hook | Effect | Recommendation |
| --- | --- | --- | --- |
| Precise (default) | `View.onFilterTouchEventForSecurity` → `true` | Only bypasses the framework's filter decision; the event keeps its real flags | Daily use |
| Compat (experimental) | `MotionEvent.getFlags()` | Also clears the obscured bit seen by the app itself | Only when Precise is not enough |

## Security

`filterTouchesWhenObscured` is the last app-side defense against tapjacking. This module disables it for the apps you choose: a malicious overlay could then trick taps inside those apps, including authorization or payment flows. Only enable it for apps you trust and keep Compat mode off unless troubleshooting. The module is off with an empty whitelist on first install.

`FLAG_WINDOW_IS_PARTIALLY_OBSCURED` is not bypassed, and overlays with alpha above 0.8 are blocked by the system itself; neither case is caused by this module.

## Verification and source

The full verification matrix, tester app and build instructions are in the [source repository](https://github.com/H1DDENADM1N/Let-Me-Touch#readme). The signed release APK is attached to the [source release](https://github.com/H1DDENADM1N/Let-Me-Touch/releases/latest).

## License

Apache-2.0. See the [source repository](https://github.com/H1DDENADM1N/Let-Me-Touch) for LICENSE and NOTICE.
