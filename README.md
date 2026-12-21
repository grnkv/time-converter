# ВремяРядом (PWA-конвертер часовых поясов)

Статический сайт без бэкенда и платных API. Внутри уже есть:
- `index.html` (конвертер, ползунок, день/ночь, 24ч + AM/PM + стрелочные часы, баннер cookies, Privacy Policy, Cookie Policy, Terms)
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` (установка как PWA и работа офлайн)

## Бесплатное размещение

### Вариант 1: GitHub Pages (самый удобный)
1. Создайте публичный репозиторий на GitHub (например, `time-converter`).
2. Загрузите все файлы из этой папки в корень репозитория.
3. Откройте `Settings -> Pages -> Deploy from a branch`, выберите `main` и `/ (root)`.
4. Через минуту сайт откроется по адресу `https://<ваш-ник>.github.io/time-converter/` с HTTPS и работающим PWA.

### Вариант 2: Netlify Drop (без Git)
1. Перейдите на `app.netlify.com/drop`.
2. Перетащите всю папку из архива в окно браузера.
3. Сразу получите бесплатную HTTPS-ссылку.

### Вариант 3: Cloudflare Pages
1. Создайте проект в Cloudflare Pages -> `Upload assets`.
2. Загрузите папку и опубликуйте.
