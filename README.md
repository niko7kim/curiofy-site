# site/ — сайт curiofy.app

Статический сайт на GitHub Pages (Jekyll): главная, поддержка, политика конфиденциальности
на английском (корень) и русском (`ru/`). Тексты — в `.md`, оформление — `_layouts/default.html`.

Ссылки для App Store Connect:
- Privacy Policy: https://curiofy.app/privacy/ (ru: https://curiofy.app/ru/privacy/)
- Support: https://curiofy.app/support/ (ru: https://curiofy.app/ru/support/)

Публикуется из отдельного публичного репозитория (основной репозиторий приватный).

Опубликовать изменения: `tools/site/deploy.sh "что изменилось"` (из корня проекта).
Репозиторий сайта: https://github.com/niko7kim/curiofy-site

## Оформление и поиск

- Стиль «Ночная обсерватория», как в приложении: цвета в `_layouts/default.html` (`:root`),
  заголовки — Unbounded (`assets/fonts/unbounded.woff2`, урезан до латиницы и кириллицы).
- Главная (`index.md`, `ru/index.md`) свёрстана HTML-блоками с `wide: true`; скриншоты —
  `assets/shots/`, картинка для соцсетей — `assets/og.jpg` (1200×630).
- Для поиска: `description`, Open Graph, `canonical`, `hreflang` (en ↔ ru по полю `alt`),
  JSON-LD приложения (`jsonld` во front matter), `sitemap.xml` (плагин jekyll-sitemap),
  `robots.txt`.
- Google Search Console: ресурс «Домен» curiofy.app, подтверждение TXT-записью в DNS Porkbun,
  затем отправить `https://curiofy.app/sitemap.xml`.

Проверить локально: `gem install jekyll jekyll-sitemap webrick`, затем `jekyll serve` в папке `site/`.
