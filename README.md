# AntiBrows — free local antidetect browser for Windows

[Русская версия](README.ru.md) · [Download](https://github.com/Polovnlk/AntiBrows/releases/latest) · [What is spoofed and what is not](docs/CAPABILITY_MATRIX.en.md)

Manage isolated browser profiles on your own computer. Every profile has its own fingerprint, proxy, cookies, tabs and saved accounts. No cloud, no registration, no subscription, no telemetry: everything is stored on your PC.

![Main window](img/main-en.png)

## Download

| File | For whom |
|---|---|
| [AntiBrows-setup.exe](https://github.com/Polovnlk/AntiBrows/releases/latest/download/AntiBrows-setup.exe) | Regular installation |
| [AntiBrows-folder.zip](https://github.com/Polovnlk/AntiBrows/releases/latest/download/AntiBrows-folder.zip) | No installation: unpack and run `AntiBrows.exe`. Starts fastest; data is kept inside the folder, in `AntiBrows-data`, so the program and its data move as one folder |
| [AntiBrows-portable.exe](https://github.com/Polovnlk/AntiBrows/releases/latest/download/AntiBrows-portable.exe) | A single file. Unpacks on every start, about 15 seconds |

Windows 10 or 11, 64-bit, about 2 GB of disk space. Browser cores are included: our own core on Chromium 158 (default), Chromium 150 and 144. The Firefox engine (Camoufox, 1.3 GB) is downloaded with a button in the settings.

The builds are not code-signed, so Windows SmartScreen will show a warning: "More info" → "Run anyway". Checksums are in `SHA256SUMS.txt` of every release.

**Updating the folder version.** The program updates itself and does not touch your data. If you update by hand, unpack the new version over the old folder, replacing files. Do not delete the whole folder: your data (`AntiBrows-data`) is inside it. Earlier versions kept the data next to the folder: if it is there, the program uses it from there.

### Linux (experimental)

| File | For whom |
|---|---|
| [AntiBrows-linux-x86_64.AppImage](https://github.com/Polovnlk/AntiBrows/releases/latest/download/AntiBrows-linux-x86_64.AppImage) | A single file: make it executable (`chmod +x`) and run it |
| [AntiBrows-linux-x64.tar.gz](https://github.com/Polovnlk/AntiBrows/releases/latest/download/AntiBrows-linux-x64.tar.gz) | An archive: unpack it and run `antibrows` |

Linux x86-64. The core is our own Chromium 158 build for Linux; fonts with Windows metrics are included. Tested only in WSL (Ubuntu 24.04), not on a real Linux computer: please report problems in Issues. Updates come only from the release page. There is no window synchronizer, and team cookies do not move between Windows and Linux.

## Features

**Profiles**
- Folders, tags, statuses, favorites, notes, search. Tested with a million profiles.
- Bulk creation, templates, import from CSV/XLSX, export and import with a passphrase.
- Tabs are restored, start pages can depend on the proxy country.
- Archive for unused profiles, trash, scheduled backups.

**Fingerprint**
- Chrome, Edge, Chromium, Opera, Vivaldi and Firefox (Camoufox engine); Windows, macOS and Android profiles.
- User-Agent and Client Hints, CPU, memory, screen, fonts, WebGL vendor and parameters, audio, time zone, language and geolocation by the proxy IP, WebRTC with the proxy address (core 158, no UDP leaves the computer), WebGPU with the same graphics card as WebGL (core 158), port scan protection.
- Canvas and the WebGL image are unique per profile, speech voices follow the profile language, cameras and microphones are its own (core 158).
- Spoofing is done by the browser core, not by scripts in pages: our own core based on ungoogled-chromium with fixed [fingerprint-chromium](https://github.com/adryfish/fingerprint-chromium) patches.
- A built-in check shows what matches and what does not for a particular profile.

**Proxies**
- HTTP, HTTPS, SOCKS4, SOCKS5 and SSH with login and password, list import, bulk check, IP rotation by link.
- A proxy line in any common form (`host:port:login:password`, `login:password@host:port`, `host:port@login:password`) is split into fields by itself; your own proxy can be added right in the profile window. A wrongly chosen type (SOCKS4 instead of SOCKS5 and so on) is detected by asking the server, and corrected.
- Providers: ResiProx, NodeMaven, NaProxy, ThorData, 911Proxy, ASocks, Floppydata, Decodo, Oxylabs, IPRoyal, Evomi. Connect by pasting one line from your dashboard or an API key; the "Buy" button opens the provider's site. The link may be a partner link: your price is the same, the author may receive a commission. ResiProx shows the traffic left; IPRoyal does too if you add its API token (optional).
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
- Window synchronizer, hotkeys, quick temporary profiles, extensions from a folder, a `.crx` or a Chrome / Edge store link. Inside a Chrome profile the Chrome Web Store installs extensions straight into that profile, with either of its buttons: "Add to Chrome" or "Install Chrome".
- Tray menu, start with Windows, light and dark theme. Languages: English, Russian, Ukrainian, Chinese, Spanish, Portuguese, Vietnamese, Turkish (the last six are machine translations, not proofread).
- Updates from GitHub: only changed parts are downloaded, every update is signed (Ed25519) and rolled back on an error. Can be turned off.

**Team and automation**
- Teamwork through a shared folder: a network folder or a Yandex Disk, Dropbox, Google Drive or OneDrive folder. No server of your own. Profiles in the folder are encrypted with the team passphrase, move together with site logins and are open on one computer at a time.
- No-code scenarios: open an address, wait, click, type, scroll — on selected profiles, several at once.
- A local API for your own programs: profiles, start with an address for Playwright and Puppeteer, proxies ([description](docs/API.md)). Off by default, listens only on this computer.

![Fingerprint](img/fingerprint-en.png)

## What it does not do

The program does not make a browser invisible. An Android profile has the GPU of its phone model, but WebGL extensions and the rendered image come from the computer. Profiles already opened with core 150 stay on it, and there canvas and voices are not spoofed. The full list is in the [capability matrix](docs/CAPABILITY_MATRIX.en.md).

No automatic sign-ups and no captcha solving.

Use it lawfully and follow the rules of the sites you visit.

## Privacy and security

- Profiles, proxies and passwords stay on your computer. Passwords, proxy data and phone numbers are encrypted with your Windows account key (DPAPI). Logins and emails are stored openly for search. If you connect a team shared folder, profiles go there only encrypted with the passphrase.
- Network requests: the IP check service, IP reputation databases, the proxy providers you connected, the rotation link you set, GitHub for updates and the Firefox engine, and the Chrome store when you add an extension by link. Reputation checks and updates can be turned off.
- The browser cores are not signed: 158 is built by us from open sources, 150 and 144 come from a third party. Check them with your antivirus.

## License

Free to use, as is, without any warranty. Third-party components keep their own licenses: [THIRD_PARTY.md](THIRD_PARTY.md).

Found a bug or want a feature? Open an [issue](https://github.com/Polovnlk/AntiBrows/issues). Please do not post passwords, proxy data or logs with personal data.

---

<sub>antidetect browser, anti-detect browser, multi-account browser, browser profile manager, browser fingerprint, multi-login, proxy manager, residential proxies, fingerprint-chromium, Windows, free alternative to paid antidetect browsers</sub>
