<p align="center"><img src="docs/icon-256.png" width="96" alt="UnleashedHarness icon"></p>

<h1 align="center">UnleashedHarness</h1>

<p align="center">
The desktop and Android chat app for <a href="https://unleashedapi.com">UnleashedAPI</a>: uncensored open-weight models,<br>
in one small native program for Windows, macOS, Linux and Android.
</p>

<p align="center">
<a href="../../releases/latest"><b>⬇ Download the latest release</b></a> ·
<a href="https://unleashedapi.com">unleashedapi.com</a> ·
<a href="https://unleashedapi.com/get-started.html">Getting started</a> ·
<a href="../../issues">Report a problem</a>
</p>

![UnleashedHarness chat](docs/screenshot-chat.png)

This repository holds the **ready-to-run builds** of UnleashedHarness and their checksums. The
source code is private. You need an UnleashedAPI account: sign in with your email, or paste an
API key (`ulk_…`) from your account page.

## Download

Open **[Releases](../../releases/latest)** and pick the file for your system:

| System | File | Notes |
|---|---|---|
| Windows 10/11 (x64) | `UnleashedHarness-windows-x86_64.exe` | One portable file. No installer, no runtime to install |
| Windows 11 on Arm | `UnleashedHarness-windows-arm64.exe` | Native Arm build, included when that build succeeds |
| macOS 11 or later (Intel and Apple silicon) | `UnleashedHarness-macos-universal.zip` | Unzip, then allow it once ([see below](#macos-allow-it-once)) |
| Linux x86_64 | `UnleashedHarness-linux-x86_64.tar.gz` | The program, a `.desktop` entry and an icon |
| Android 8 or later (arm64, armv7) | `UnleashedHarness-android*.apk` | Install it by hand; allow "install unknown apps" for your browser or file manager |

Every release includes `SHA256SUMS.txt`. Check your download against it:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing      # Linux / macOS (macOS: shasum -a 256 -c)
```

```powershell
Get-FileHash .\UnleashedHarness-windows-x86_64.exe -Algorithm SHA256   # compare with SHA256SUMS.txt
```

### Windows

Download the `.exe` and run it. It's portable: put it anywhere (Downloads, a USB stick). Your
chats and settings are kept in the `UnleashedHarness-data` folder next to it. Your key and
sign-in session go to Windows Credential Manager, never into that folder.

Windows SmartScreen may warn about a new download. Click **More info → Run anyway**.

### macOS: allow it once

The app is signed but not notarized, so macOS asks once:

- **macOS 15 (Sequoia) and later:** open the app (it's blocked), then go to **System Settings →
  Privacy & Security**, scroll down, click **Open Anyway** next to UnleashedHarness and confirm.
- **macOS 11–14:** right-click (or Control-click) UnleashedHarness.app → **Open** → **Open**.

After that it opens normally.

### Linux

```bash
tar -xzf UnleashedHarness-linux-x86_64.tar.gz
cd UnleashedHarness-linux-x86_64 && ./unleashed-harness
```

Keys are stored in your desktop's Secret Service (GNOME Keyring, KWallet). Without one, the app
keeps them for the current session only.

### Android

Download the `.apk` on your phone and open it. Android asks you to confirm the install.
`-debug-signed` builds are test builds: uninstall one before installing a normal release.

## Signing in

- **Email and password.** Sign in, or reset a forgotten password with an emailed code.
- **New here?** Pick a plan at <https://unleashedapi.com/#pricing>, then sign in here with the
  same email. Accounts are created at checkout, not in the app.
- **Email me a code.** Type your email and enter the 8-character code it sends. Only type that
  code into this app; no website asks for it.
- **Paste an API key** from your account page.

The app never sends or stores your password. It turns it into a one-way key on your device and
sends only that.

## What it does

| | |
|---|---|
| **Chat** | Streaming replies, Markdown and code blocks, regenerate, edit and resend, branch a conversation from any message |
| **Models** | Every model on your plan, from the model picker. Compare two models side by side on one prompt (⚖) |
| **Personas and prompts** | Built-in personas (Code partner, Concise, Editor, Tutor, Analyst) plus your own; a library of saved prompts |
| **Tuning** | Temperature, top-p, penalties, max tokens and seed per chat (≡ Tune) |
| **Find things** | Full-text search across every chat, pinned chats, starred messages |
| **Files** | Drag and drop text or code files into a message (up to 8 files of 512 KB) |
| **Export** | Copy a chat as Markdown, or save it as Markdown or JSON |
| **Keyboard first** | Command palette (Ctrl+K), shortcuts for everything, a Quick ask window from anywhere (Ctrl+Shift+Space, Windows) |
| **Your account** | Usage windows, credits and saved resets; your API keys; plan checkout by card or crypto; card billing; referrals. The same account as the website |
| **Updates** | Checks for updates and installs them when you quit. Every update is verified (Ed25519 signature, exact size and SHA-256) before it's used |
| **Themes** | Dark and light, four accent colours, text size from 80 % to 160 % |
| **Accessibility** | Screen reader labels on every control, full keyboard navigation, WCAG contrast in both themes |

| | |
|---|---|
| ![Empty state](docs/screenshot-empty.png) | ![Light theme](docs/screenshot-chat-light.png) |
| ![Command palette](docs/screenshot-palette.png) | ![Model compare](docs/screenshot-compare.png) |
| ![Personas and prompts](docs/screenshot-library.png) | ![Quick ask](docs/screenshot-quick.png) |
| ![Account and usage](docs/screenshot-account.png) | ![Manage keys, plan and referrals](docs/screenshot-manage.png) |
| ![Sign in](docs/screenshot-signin.png) | ![Settings](docs/screenshot-settings.png) |

## Privacy and security

- **No telemetry.** The app talks only to `https://api.unleashedapi.com`, over HTTPS, and never
  follows redirects.
- **Your key stays in your OS credential store** (Windows Credential Manager, macOS Keychain,
  Secret Service, Android Keystore). It never goes into chat files, settings, logs or exports.
- **Your chats stay on your device**, in a local database next to the app.
- **No web view.** Replies are drawn as native text. Images and HTML in replies are never loaded.
- Checkout and billing links open in your browser only on Stripe, NOWPayments or unleashedapi.com.

## Help

- Getting started, plans and pricing: <https://unleashedapi.com>
- Your account, keys and refunds: <https://unleashedapi.com/manage.html>
- Problems with the app: [open an issue](../../issues) (never post your API key or a sign-in code),
  or email <support@unleashedapi.com>.

## License

Copyright © 2026 UnleashedAPI. All rights reserved. You may download and use these builds with an
UnleashedAPI account. Don't modify, redistribute or resell them. The source code is not public.
