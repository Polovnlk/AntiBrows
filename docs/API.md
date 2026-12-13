# AntiBrows API

[Русский](#русский) · [English](#english)

## Русский

Локальный API для ваших программ и скриптов: список профилей, создание, запуск, подключение и остановка. Включается в программе: **Настройки → API**. Слушает только `127.0.0.1`, каждый запрос — с ключом из настроек в заголовке `X-Api-Key` (или `Authorization: Bearer <ключ>`). Запросы со страниц браузера (с заголовком `Origin`) отклоняются.

Адрес: `http://127.0.0.1:<порт>/api/v1`, порт по умолчанию 36912. Ответы — JSON, ошибки — `{"error": "…"}` с кодом 400, 401, 403, 404 или 409.

| Запрос | Что делает |
|---|---|
| `GET /profiles?search=&folderId=&limit=100&offset=0` | Список профилей: `id`, `name`, `folderId`, `os`, `proxyId`, `tagIds`, `note`, `running` |
| `GET /profiles/<id>` | Один профиль, с полем `browser` |
| `POST /profiles` `{"name","os","browser","proxyId","folderId","note"}` | Создать профиль. `os`: windows, macos, linux, android, random; `browser`: Chrome, Edge, Firefox и др. Отпечаток выбирается сам |
| `POST /profiles/<id>/start` `{"hidden": false}` | Запустить. Ответ: `wsEndpoint`, `debugPort`, `engine` (`chromium` или `firefox`), `ip` |
| `POST /profiles/<id>/stop` | Закрыть |
| `GET /running` | Запущенные профили и их порты отладки |
| `GET /proxies` · `POST /proxies {"line","type"}` | Список прокси, добавить строкой: `host:port:логин:пароль`, `логин:пароль@host:port`, `host:port@логин:пароль`, `тип://логин:пароль@host:port` |

К `wsEndpoint` подключаются Playwright (`chromium.connectOverCDP`), Puppeteer (`puppeteer.connect({ browserWSEndpoint })`) и Selenium через CDP. У профилей Firefox `wsEndpoint` — адрес WebDriver BiDi. Подмена отпечатка, прокси и всё остальное уже настроены программой: ничего менять не нужно.

```js
const KEY = '…'; const base = 'http://127.0.0.1:36912/api/v1';
const r = await (await fetch(`${base}/profiles/<id>/start`, { method: 'POST', headers: { 'X-Api-Key': KEY } })).json();
const browser = await chromium.connectOverCDP(r.wsEndpoint);   // Playwright
const page = browser.contexts()[0].pages()[0] ?? await browser.contexts()[0].newPage();
await page.goto('https://example.com/');
```

Пароли сайтов, печать клавишами и синхронизатор работают и в профилях, запущенных через API. Решения капчи и автоматической регистрации в программе нет.

## English

A local API for your own programs and scripts: list, create, start, connect to and stop profiles. Enable it in **Settings → API**. It listens on `127.0.0.1` only; every request carries the key from the settings in the `X-Api-Key` header (or `Authorization: Bearer <key>`). Requests from browser pages (with an `Origin` header) are rejected.

Base address: `http://127.0.0.1:<port>/api/v1`, default port 36912. Responses are JSON; errors are `{"error": "…"}` with status 400, 401, 403, 404 or 409.

| Request | What it does |
|---|---|
| `GET /profiles?search=&folderId=&limit=100&offset=0` | Profile list: `id`, `name`, `folderId`, `os`, `proxyId`, `tagIds`, `note`, `running` |
| `GET /profiles/<id>` | One profile, with `browser` |
| `POST /profiles` `{"name","os","browser","proxyId","folderId","note"}` | Create a profile. `os`: windows, macos, linux, android, random; `browser`: Chrome, Edge, Firefox etc. The fingerprint is chosen automatically |
| `POST /profiles/<id>/start` `{"hidden": false}` | Start it. Returns `wsEndpoint`, `debugPort`, `engine` (`chromium` or `firefox`), `ip` |
| `POST /profiles/<id>/stop` | Close it |
| `GET /running` | Running profiles and their debugging ports |
| `GET /proxies` · `POST /proxies {"line","type"}` | List proxies, add one as a line: `host:port:login:password`, `login:password@host:port`, `host:port@login:password`, `type://login:password@host:port` |

Playwright (`chromium.connectOverCDP`), Puppeteer (`puppeteer.connect({ browserWSEndpoint })`) and Selenium over CDP connect to `wsEndpoint`. For Firefox profiles `wsEndpoint` is a WebDriver BiDi address. The fingerprint, the proxy and everything else are already set up by the program.

There is no captcha solving or automatic sign-up in the program.
