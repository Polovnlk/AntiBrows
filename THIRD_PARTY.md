# Сторонние компоненты

| Компонент | Лицензия | Где взят |
|---|---|---|
| Ядро 158.0.8127.107: собрано из ungoogled-chromium 158.0.8127.107 (сборка для Windows 158.0.8127.107-1.1, для Linux — portablelinux 158.0.8127.107-1) с патчами fingerprint-chromium 148.0.7778.215, перенесёнными и исправленными, и своими патчами | BSD-3-Clause | https://github.com/ungoogled-software/ungoogled-chromium, https://github.com/ungoogled-software/ungoogled-chromium-windows, https://github.com/ungoogled-software/ungoogled-chromium-portablelinux, https://github.com/adryfish/fingerprint-chromium |
| fingerprint-chromium 150.0.7871.186 и 144.0.7559.132 (на основе ungoogled-chromium и Chromium) | BSD-3-Clause | https://github.com/adryfish/fingerprint-chromium |
| Electron | MIT | https://github.com/electron/electron |
| React, React DOM | MIT | https://react.dev |
| tar | BlueOak-1.0.0 | https://github.com/isaacs/node-tar |
| yauzl, yazl | MIT | https://github.com/thejoshwolfe |

Лицензии составных частей Chromium доступны в ядре по адресу `chrome://credits`.

## BSD-3-Clause (ungoogled-chromium, fingerprint-chromium)

Copyright (c) 2015-2023, The ungoogled-chromium Authors. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Camoufox и CamouCore

Движок Firefox — Camoufox (https://github.com/daijro/camoufox), лицензия MPL-2.0; программа его не содержит, а скачивает по кнопке. Списки шрифтов систем и классы видеокарт Firefox взяты из CamouCore (https://github.com/CamouBrowser/camoucore), лицензия MIT:

> Copyright (c) 2026 JWriter20 and the CamouCore contributors
> Copyright (c) 2024-2026 daijro and the Camoufox contributors
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.

## Шрифты в версии для Linux

Шрифты с метриками шрифтов Windows (`resources/fonts`, только в версии для Linux), из пакетов Ubuntu; полные тексты лицензий лежат рядом со шрифтами (`*.copyright`):

- Liberation Sans, Serif, Mono 2.1 (https://github.com/liberationfonts/liberation-fonts) — SIL Open Font License 1.1, © Red Hat, Inc.
- Carlito (https://github.com/googlefonts/carlito) — SIL Open Font License 1.1, © tyPoland Łukasz Dziedzic.
- Caladea (https://github.com/huertatipografica/Caladea) — Apache License 2.0, © Andrés Torresi, Carolina Giovanoli, Google.
- Noto Color Emoji (https://github.com/googlefonts/noto-emoji) — SIL Open Font License 1.1, © Google.
- Noto Sans CJK (https://github.com/notofonts/noto-cjk) — SIL Open Font License 1.1, © Adobe, Google.
