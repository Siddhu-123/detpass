<a id="readme-top"></a>

<div align="center">

<img src="ios/DetPass/Assets.xcassets/AppIcon.appiconset/Icon-1024.png" width="96" alt="DetPass app icon" />

<h1>DetPass</h1>

<p><b>A deterministic password generator with no vault, sync or account: one secret and a site name produce the same password in Chrome and on iPhone.</b><br/>
Chrome extension and SwiftUI app derive 100,000 PBKDF2 iterations locally, then clear the clipboard after 30 seconds.</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white" alt="Swift" />
  <img src="https://img.shields.io/badge/Chrome-MV3-4285F4?logo=googlechrome&logoColor=white" alt="Chrome Manifest V3" />
  <img src="https://img.shields.io/badge/iOS-17%2B-000000?logo=apple&logoColor=white" alt="iOS 17 and later" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License MIT" />
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status active" />
</p>

</div>

<p align="center"><img src="docs/screenshots/chrome-popup.png" alt="DetPass Chrome extension popup" width="380" /></p>

## Highlights

- **Same derivation on two platforms.** PBKDF2-HMAC-SHA256 in JavaScript and Swift is pinned by shared test vectors over six secret/site pairs.
- **Nothing is stored.** The secret and site stay in memory; the extension requests no storage permission and there is no backend, database or network sync.
- **Timed clipboard cleanup.** A background alarm and offscreen document clear copies from Chrome, while iOS uses an expiring, non-Universal pasteboard item.
- **Cross-platform widget.** The Home Screen widget mirrors the extension UI and deep-links into the app for secure text entry.

## Features

- Same PBKDF2-HMAC-SHA256 derivation in JavaScript and Swift, pinned by shared test vectors.
- The extension fills the site field from the active tab's hostname and strips a leading `www.`.
- Passwords use a 12-character default length and the alphabet `a-z A-Z 0-9 @ $ - _`.
- The secret and site stay in memory only; the password is copied only when clicked or tapped.
- Copied passwords clear after 30 seconds: the extension uses a background alarm and an offscreen document, iOS uses an expiring, non-Universal pasteboard item.
- The iPhone app has no storage; the Home Screen widget mirrors the extension UI and deep-links into the app for text entry.

## How it works

```mermaid
flowchart LR
  A["Secret and site entered"] --> B["PBKDF2 HMAC SHA256 with 100000 iterations"]
  B --> C["256 derived bits"]
  C --> D["Map bytes to 12 characters"]
  D --> E["Copy on click or tap"]
  E --> F["Clipboard cleared after 30 seconds"]
  G["Widget deep links into the app"] --> A
  H["Active tab hostname fills the site"] --> A
```

```text
password = f(PBKDF2-HMAC-SHA256(secret, salt = "detpass-v1|" + site, 100,000 iterations))
```

256 derived bits map onto a 12-character password. One character from each class (upper, lower, digit, special) is placed using further bytes of the derived key. The Swift implementation matches the extension's output byte for byte; for example `my little secret` + `example.com` produces `Cfgd_lAexV9@`.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Chrome extension popup and active-tab site fill | ✅ Done | Manifest V3, `popup.js`, `background.js`, `content_script.js` |
| Deterministic derivation in both front ends | ✅ Done | 100,000 PBKDF2 iterations, 256 derived bits, 12 characters |
| 30-second clipboard clearing | ✅ Done | Extension alarm/offscreen document and iOS pasteboard expiry |
| SwiftUI iPhone app and WidgetKit widget | ✅ Done | Widget opens the app because WidgetKit cannot accept secure text input |
| Byte-for-byte matching test vectors | ✅ Done | `DetPassTests` covers six secret/site pairs |
| Guarantee every character class is present | ⏳ Planned | Class placement can overwrite itself; left as is for now because a fix would change existing passwords |

## Quick start

Chrome extension:

1. Open `chrome://extensions` and enable **Developer mode**.
2. Choose **Load unpacked** and select the `det-pass` folder.
3. Click the toolbar icon, enter your secret, press Enter, then click the password to copy it.

iPhone app and widget:

- Requires Xcode 15 or later and iOS 17 or later.

1. Open `ios/DetPass.xcodeproj`.
2. For a real device, set your Apple development team on both the `DetPass` and `DetPassWidget` targets.
3. Select the `DetPass` scheme and run on a simulator or device.

<details>
<summary><b>Project structure</b></summary>

```
.
├── det-pass/     # Chrome extension: popup, background alarms, content script, icons
├── ios/
│   ├── DetPass/        # SwiftUI app, generator and theme
│   ├── DetPassWidget/  # Home Screen widget that deep-links into the app
│   └── DetPassTests/   # Generator test vectors
└── LICENSE       # MIT
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| Extension | JavaScript, Web Crypto API and Chrome extension APIs (`activeTab`, `scripting`, `alarms`, `offscreen`) |
| iPhone app | Swift 5, SwiftUI, CommonCrypto and WidgetKit; iOS 17 deployment target |
| Backend | None: no storage, database or network sync |

## Configuration

The extension requests `activeTab`, `scripting`, `alarms` and `offscreen` permissions plus `<all_urls>` host access to fill the site from the current tab. The secret is never written to storage.

## Testing

Run the `DetPassTests` target from `ios/DetPass.xcodeproj` (⌘U). The tests pin the shared vectors and the empty-input error message.

## Known limitations

- This is a personal project and has not had an independent security review.
- A required character class can occasionally be missing: the class placement can overwrite itself, and roughly 3% of random secrets produce a password without one of upper, lower, digit or special. A fix would change existing passwords.
- The secret is the only secret. Anyone who knows it and a site name can regenerate the password, and changing the secret changes every password. Use a long, unique passphrase.
- WidgetKit cannot accept text input, so the widget opens the app where you enter the secret.

## License

[MIT](LICENSE) © 2026 B S Siddhartha.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
