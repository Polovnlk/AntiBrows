# What is spoofed and what is not

Measured on Windows 11 with our own scripts. "Flag" is a browser core switch, "CDP" is a debugging protocol command. The fingerprint is never spoofed by scripts in pages. The only script injected into pages serves saved site passwords: it runs in an isolated world and does not touch the fingerprint.

Cores: 158 (default; our own build of ungoogled-chromium with fixed fingerprint-chromium patches), 150 (profiles already opened with it stay on it), 144 (for Opera and Vivaldi). Russian version: [CAPABILITY_MATRIX.md](CAPABILITY_MATRIX.md).

| Parameter | Status | Notes |
|---|---|---|
| User-Agent, platform | Works | Consistent in pages, workers and headers |
| Client Hints | Works | Brand, architecture, full version; on 158 the version matches the latest real stable 158 releases (Chrome 158.0.8127.109, Edge 158.0.4370.61, Chrome for Android 158.0.8127.108) |
| Browser brand | Chrome, Edge, Chromium on all cores; Opera and Vivaldi on 144 only | Brave and others are not offered: sites would see a contradiction |
| Browser version | Equals the core version | It must match TLS, so it cannot be changed |
| macOS | Partial | Rendering of canvas and WebGL comes from Windows |
| Linux | Weak | WebGL reports Direct3D11 |
| Android | 158: yes, with the phone's GPU. Other cores: weak | On 158 pages, workers and headers see a phone: User-Agent, platform, Client Hints with model and Android version, no Windows fonts. The GPU is the one of the phone model (Adreno, Mali, Xclipse, in the form Chrome for Android shows them); WebGL extensions and the rendered image still come from the computer. On older cores the worker platform and fonts do not match either |
| Screen, DPR | Works, CDP | |
| Language, time zone | Works | By the proxy IP, consistent in workers |
| Geolocation | Works, CDP | By the proxy IP |
| Canvas | 158: works, on by default. Other cores: off | On 158 each profile has its own image, the same between launches; toDataURL, getImageData, toBlob and OffscreenCanvas agree; text measurement is correct, no tab crashes. On 150 spoofing crashes the tab; on 144 it breaks text measurement |
| WebGL vendor, renderer, parameters | Works | Defined by the fingerprint, the GPU cannot be chosen by hand |
| WebGL image | 158: unique per profile | Together with canvas. On other cores the same for all profiles |
| WebGPU | 158: on, named after the WebGL graphics card. Other cores: off | On 158 the adapter reports the vendor, architecture and device of the spoofed card; speed and limits are real. Turned-off WebGPU is what sites see in virtual machines. Older cores cannot spoof it, so it is off there while WebGL is spoofed |
| AudioContext | Weak | Few variants |
| Fonts | Works | The set matches the OS. On 158 macOS and Linux profiles render emoji, CJK and monospaced text correctly (broken on older cores) |
| CPU, memory | Works | Memory is always 8 GB on core 144; on 158 it is also sent in the Device-Memory header |
| Cameras and microphones | 158: own for each profile. Other cores: **not spoofed** | On 158 each profile has its own set (built-in audio, monitor speakers, headset, webcam) with English Windows names. A kind is shown only if this computer has such devices. Without permission a page sees only the kinds, as in regular Chrome. Sound and camera work through your real devices |
| Speech voices | 158: by the profile language | Windows voices of the profile language, plus the 19 Google voices for Chrome; Edge "Online (Natural)" voices are not imitated. Other cores: the list is empty |
| ClientRects | 158: works. Older cores: no visible effect | On 158 element positions shift by a fraction of a thousandth of a pixel, differently for each profile and the same after a restart; width and height do not change |
| Built-in AI (Gemini Nano) | 158, Chrome brand: as in Chrome | `LanguageModel` and `Summarizer` report "downloadable" and start a download like Chrome; there is no model. Other brands as before |
| Widevine (protected video) | From the installed Chrome | Without Chrome on the computer there is no Widevine. Google's license server answers only Google-signed Chrome, so Fingerprint flags Chrome profiles as "Browser Tampering"; Edge profiles pass. The signature cannot be faked: it is DRM protection |
| Firefox engine (Camoufox) | Downloaded in the settings | Fingerprint sees Firefox 159 without spoofing or antidetect; BrowserScan 100 %; CreepJS 0 % headless/stealth. The GPU is reported as a Firefox "class" ("…, or similar"). Site passwords, typing, synchronizer, warm-up, scenarios, check and cookies work. A profile opened through the API is not controlled by the program (Firefox allows one controller). Configured speech voices are not shown by Camoufox 159 |
| Battery | Real | |
| WebRTC | 158: the proxy address (default). Other cores: without UDP | On 158 no UDP leaves the computer: sites see a `.local` host candidate and a srflx candidate with the proxy IP, like regular Chrome. "Without UDP" (no candidates at all) and "real" are also available |
| Port scan protection | Works | The local relay rejects requests to local addresses |
| DNS | Through the proxy | No local lookups with a proxy, checked by the core network log |
| TLS / HTTP2 | Real Chromium | Not checked by external services |
| `navigator.webdriver` | `false` | |
