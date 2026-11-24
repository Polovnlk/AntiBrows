# What is spoofed and what is not

Measured on Windows 11 with our own scripts. "Flag" is a browser core switch, "CDP" is a debugging protocol command. The fingerprint is never spoofed by scripts in pages. The only script injected into pages serves saved site passwords: it runs in an isolated world and does not touch the fingerprint.

Cores: 150 (default), 144 (for Opera and Vivaldi). Russian version: [CAPABILITY_MATRIX.md](CAPABILITY_MATRIX.md).

| Parameter | Status | Notes |
|---|---|---|
| User-Agent, platform | Works | Consistent in pages, workers and headers |
| Client Hints | Works | Brand, architecture, full version |
| Browser brand | Chrome, Edge, Chromium on all cores; Opera and Vivaldi on 144 only | Brave and others are not offered: sites would see a contradiction |
| Browser version | Equals the core version | It must match TLS, so it cannot be changed |
| macOS | Partial | WebGL image and canvas stay those of Windows |
| Linux | Weak | WebGL reports Direct3D11 |
| Android | Weak | UA, headers, screen and touch match; worker platform, GPU and fonts do not |
| Screen, DPR | Works, CDP | |
| Language, time zone | Works | By the proxy IP, consistent in workers |
| Geolocation | Works, CDP | By the proxy IP |
| Canvas | **Not spoofed by default** | On 150 spoofing crashes the tab; on 144 it breaks text measurement |
| WebGL vendor, renderer, parameters | Works | Defined by the fingerprint, the GPU cannot be chosen by hand |
| WebGL image | **Not spoofed** | The same for all profiles |
| WebGPU | Turned off | It cannot be spoofed |
| AudioContext | Weak | Few variants |
| Fonts | Works | The set matches the OS |
| CPU, memory | Works | Memory is always 8 GB on core 144 |
| Media devices | **Not spoofed** | |
| Speech voices | **Not spoofed** | The list is empty, while in regular Chrome it is not |
| ClientRects | No visible effect | |
| Battery | Real | |
| WebRTC | "Without UDP" works, "real" works | A mode with the proxy address does not exist in the core |
| Port scan protection | Works | The local relay rejects requests to local addresses |
| DNS | Through the proxy | No local lookups with a proxy, checked by the core network log |
| TLS / HTTP2 | Real Chromium | Not checked by external services |
| `navigator.webdriver` | `false` | |
