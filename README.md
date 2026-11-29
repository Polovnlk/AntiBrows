# AntiBrows — free local antidetect browser for Windows

[Русская версия](README.ru.md) · [Download](https://github.com/Polovnlk/AntiBrows/releases/latest) · [What is spoofed and what is not](docs/CAPABILITY_MATRIX.en.md)

Manage isolated browser profiles on your own computer. Every profile has its own fingerprint, proxy, cookies, tabs and saved accounts. No cloud, no registration, no subscription, no telemetry: everything is stored on your PC.

![Main window](img/main-en.png)

## Download

| File | For whom |
|---|---|
| [AntiBrows-setup.exe](https://github.com/Polovnlk/AntiBrows/releases/latest/download/AntiBrows-setup.exe) | Regular installation |
| [AntiBrows-folder.zip](https://github.com/Polovnlk/AntiBrows/releases/latest/download/AntiBrows-folder.zip) | No installation: unpack and run `AntiBrows.exe`. Starts fastest, data is kept next to the folder |
| [AntiBrows-portable.exe](https://github.com/Polovnlk/AntiBrows/releases/latest/download/AntiBrows-portable.exe) | A single file. Unpacks on every start, about 15 seconds |

Windows 10 or 11, 64-bit, about 2 GB of disk space. Browser cores are included: our own core on Chromium 158 (default), Chromium 150 and 144.

The builds are not code-signed, so Windows SmartScreen will show a warning: "More info" → "Run anyway". Checksums are in `SHA256SUMS.txt` of every release.

## Features

**Profiles**
- Folders, tags, statuses, favorites, notes, search. Tested with a million profiles.
- Bulk creation, templates, import from CSV/XLSX, export and import with a passphrase.
- Tabs are restored, start pages can depend on the proxy country.
- Archive for unused profiles, trash, scheduled backups.

**Fingerprint**
- Chrome, Edge, Chromium, Opera and Vivaldi; Windows, macOS and Android profiles.
- User-Agent and Client Hints, CPU, memory, screen, fonts, WebGL vendor and parameters, audio, time zone, language and geolocation by the proxy IP, WebRTC with the proxy address (core 158, no UDP leaves the computer), WebGPU with the same graphics card as WebGL (core 158), port scan protection.
- Canvas and the WebGL image are unique per profile, speech voices follow the profile language.
- Spoofing is done by the browser core, not by scripts in pages: our own core based on ungoogled-chromium with fixed [fingerprint-chromium](https://github.com/adryfish/fingerprint-chromium) patches.
- A built-in check shows what matches and what does not for a particular profile.

**Proxies**
- HTTP, HTTPS, SOCKS5 with login and password, list import, bulk check, IP rotation by link.
- Providers: ResiProx, NodeMaven, NaProxy, ThorData, 911Proxy, ASocks, Floppydata. Connect by pasting one line from your dashboard or an API key.
- IP reputation check: proxycheck.io, ip-api.com, StopForumSpam, DroneBL, SpamCop, blocklist.de, Spamhaus. A bad address is replaced.
- IPv4-only mode, DNS through the proxy. If the proxy is down, the profile does not go out directly.
- A warning before anything that uses proxy traffic, with an estimate.
- Optional IP watching while profiles run: you are told if the address changes or the proxy stops responding. About 0.7 KB per check.

![Proxies](img/proxies-en.png)

**Accounts**
- Saves logins and passwords per profile and fills them in: by typing, by pasting or instantly.
- Generates strong passwords on sign-up pages by your rules.
- Copies accounts as plain text for Excel and Google Sheets, `login:pass` and other formats.
- Names like `name#1234` with a link are captured when you select them.
- 2FA codes: the authenticator key is stored encrypted in the account, the program shows the 6-digit code and types it with a hotkey.

**Cookies and warm-up**
- Cookie import and export (JSON, Netscape).
- Warm-up visits ordinary sites from a built-in pool of 620 sites in 20 countries. It can bypass the proxy to save traffic.

**Convenience**
- Window synchronizer, hotkeys, quick temporary profiles, extensions from a folder or `.crx`.
- Tray menu, start with Windows, light and dark theme, English and Russian interface.
- Updates from GitHub: only changed parts are downloaded, every update is signed (Ed25519) and rolled back on an error. Can be turned off.

![Fingerprint](img/fingerprint-en.png)

## What it does not do

The program does not make a browser invisible. Media devices are **not** spoofed; the Android profile has the graphics card of a Windows computer. Profiles already opened with core 150 stay on it, and there canvas and voices are not spoofed. The full list is in the [capability matrix](docs/CAPABILITY_MATRIX.en.md).

It is made for manual work: no automatic sign-ups, no captcha solving, no public API, no cloud, no teams.

Use it lawfully and follow the rules of the sites you visit.

## Privacy and security

- Profiles, proxies and passwords stay on your computer. Passwords, proxy data and phone numbers are encrypted with your Windows account key (DPAPI). Logins and emails are stored openly for search.
- Network requests: the IP check service, IP reputation databases, the proxy providers you connected, the rotation link you set, and GitHub for updates. Reputation checks and updates can be turned off.
- The browser cores are not signed: 158 is built by us from open sources, 150 and 144 come from a third party. Check them with your antivirus.

## License

Free to use, as is, without any warranty. Third-party components keep their own licenses: [THIRD_PARTY.md](THIRD_PARTY.md).

Found a bug or want a feature? Open an [issue](https://github.com/Polovnlk/AntiBrows/issues). Please do not post passwords, proxy data or logs with personal data.

---

<sub>antidetect browser, anti-detect browser, multi-account browser, browser profile manager, browser fingerprint, multi-login, proxy manager, residential proxies, fingerprint-chromium, Windows, free alternative to paid antidetect browsers</sub>
