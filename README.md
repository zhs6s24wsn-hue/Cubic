# Кубик Рубика 3D — Telegram Mini App

Вся игра в одном файле [`index.html`](index.html): без сборки и зависимостей. Three.js подтягивается с CDN, звук синтезируется в WebAudio, рекорды живут в localStorage и в CloudStorage Telegram.

## Что умеет

- Куб 3×3 с инерцией поворота граней, тени, конфетти, тактильная отдача.
- Управление одним пальцем: по грани — поворот грани, по фону — вращение куба по кругу; два пальца — зум.
- Таймер, счётчик ходов, три сложности, автосборка (без засчёта рекорда).
- Достижения, история сборок, личные рекорды.
- Лидерборд: если у страницы есть API `/api/leaderboard` и `/api/score`, игра подключается к нему сама, иначе показывает офлайн-демо и свой рекорд.
- Мобильная оптимизация: рендер по требованию, авто-качество по FPS, плотность пикселей под телефон, безопасные зоны «чёлки», полноэкранный режим Telegram.

## Запустить локально

Просто открыть `index.html` в браузере. Либо отдать статикой:

```
npx serve .
```

## Выложить страницу

Репозиторий: `https://github.com/zhs6s24wsn-hue/Cubic` (приватный, код уже там).

### GitHub Pages — три клика

1. Открыть `https://github.com/zhs6s24wsn-hue/Cubic/settings` и войти в свой аккаунт — настройки репозитория может менять только владелец.
2. Settings → General → Danger Zone → Change visibility → Make public (Pages на приватном репозитории недоступны без платного плана).
3. Settings → Pages → Source: Deploy from a branch → Branch: `main`, папка `/ (root)` → Save.

Через минуту игра откроется по адресу `https://zhs6s24wsn-hue.github.io/Cubic/` — эту ссылку и вставлять в BotFather.

### Если Telegram превратил адрес в `xn--…`

Двойной дефис в `cubic-ff2m--preview.freemilk.app` некоторые клиенты перекодируют в punycode (`xn--cubic-ff2mpreview-112j.freemilk.app`), и тогда открывается страница «There's no site here». Тогда бери адрес без двойного дефиса:

- **GitHub Pages:** `https://zhs6s24wsn-hue.github.io/Cubic/` — нужен публичный репозиторий и включённые Pages (шаги выше).
- **jsDelivr прямо из репозитория:** `https://cdn.jsdelivr.net/gh/zhs6s24wsn-hue/Cubic@main/index.html` — только публичный репозиторий, Pages не нужны, отдаёт сам `index.html` по https.

Сменить адрес у уже созданного приложения: `@BotFather` → `/editapp` → выбрать приложение → Edit Web App URL.

Если страница на GitHub не нужна — бери любой другой https-адрес:

- **Vercel / Netlify / Cloudflare Pages:** импортировать репозиторий, команды сборки оставить пустыми, корень — этот каталог. Приватный репозиторий подходит.

Адрес страницы должен быть **https** — Telegram открывает Mini App только по https.

## Подключить бота

1. `@BotFather` → `/newbot` → получить токен и имя бота.
2. `@BotFather` → `/newapp` (или Bot Settings → Menu Button) → выбрать бота → вставить ссылку на страницу.
3. Открыть бота в Telegram и нажать кнопку меню.

Подробные шаги, готовые приветственные тексты и пример бота на grammY — в [BOT.md](BOT.md).

## Лидерборд (необязательно)

Игра обращается к:

- `GET /api/leaderboard?initData=…` — топ: `{ top:[{id,name,timeMs,moves}], me, total }`
- `POST /api/score` с JSON `{ initData, timeMs, moves }` — ответ `{ improved, rank }`

`initData` нужно проверять по алгоритму Telegram (HMAC-SHA256 с ключом `WebAppData`). Без этого API игра работает в офлайн-режиме — это нормально для запуска.
