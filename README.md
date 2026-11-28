# DetPass

> A deterministic password generator with no vault, sync or account: one secret and a site name produce the same password in Chrome and on iPhone.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Swift](https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white) ![Chrome](https://img.shields.io/badge/Chrome-MV3-4285F4?logo=googlechrome&logoColor=white) ![iOS](https://img.shields.io/badge/iOS-17%2B-000000?logo=apple&logoColor=white) ![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![Status](https://img.shields.io/badge/status-active-brightgreen)

## At a glance
| | |
|---|---|
| **What** | Two front ends recreate a password from a secret and site; nothing is stored |
| **Stack** | Chrome extension (Manifest V3) in JavaScript; SwiftUI app and WidgetKit widget |
| **Status** | Active |
| **Run it** | Load `det-pass/` as an unpacked extension, or run the `DetPass` scheme in Xcode |

## Features
- Same PBKDF2-HMAC-SHA256 derivation in JavaScript and Swift, pinned by shared test vectors.
- The extension fills the site field from the active tab's hostname and strips a leading `www.`.
- Passwords use a 12-character default length and the alphabet `a-z A-Z 0-9 @ $ - _`.
- The secret and site stay in memory only; the password is copied only when clicked or tapped.
- Copied passwords clear after 30 seconds: the extension uses a background alarm and an offscreen document, iOS uses an expiring, non-Universal pasteboard item.
- The iPhone app has no storage; the Home Screen widget mirrors the extension UI and deep-links into the app for text entry.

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

## Project structure
```
.
├── det-pass/     # Chrome extension: popup, background alarms, content script, icons
├── ios/
│   ├── DetPass/        # SwiftUI app, generator and theme
│   ├── DetPassWidget/  # Home Screen widget that deep-links into the app
│   └── DetPassTests/   # Generator test vectors
└── LICENSE       # MIT
```

## Tech stack
- JavaScript, Web Crypto API and Chrome extension APIs (`activeTab`, `scripting`, `alarms`, `offscreen`).
- Swift 5, SwiftUI, CommonCrypto and WidgetKit; iOS 17 deployment target.
- No backend, database or network sync.

## How it works
```
password = f(PBKDF2-HMAC-SHA256(secret, salt = "detpass-v1|" + site, 100,000 iterations))
```
- 256 derived bits map onto a 12-character password.
- One character from each class (upper, lower, digit, special) is placed using further bytes of the derived key.
- The Swift implementation matches the extension's output byte for byte; for example `my little secret` + `example.com` produces `Cfgd_lAexV9@`.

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
