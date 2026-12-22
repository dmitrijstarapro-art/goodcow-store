# GoodCow Store (goodcow.lv)

Новый интернет-магазин упаковки/товаров (аналогичная ниша TaraPro), отдельный
бренд и бизнес. Проект ведётся с нуля на новом стеке, но переиспользует
проверенные наработки по каталогу и операциям из TaraPro-скиллов.

## Статус: инициализация (2026-12-21)

## Стек (решение зафиксировано в docs/decisions/001-stack.md)
- **Платформа:** OpenCart (последняя стабильная 4.x)
- **Тема:** кастомная, минимализм, топ-тренды 2026 (крупная типографика,
  быстрый checkout, mobile-first)
- **Мультиязычность:** встроенная OpenCart i18n (multi-store/language packs)
- **Платежи:** Stripe (карты + Apple Pay через Payment Request Button)
- **Хостинг:** личный хостинг владельца (адрес/провайдер — TBD, владелец
  подключит сам)
- **Домен:** goodcow.lv (ещё не куплен на момент старта)

## Структура репозитория
- `docs/` — архитектура, решения, прогресс
- `docs/decisions/` — ADR (architecture decision records), пронумерованы
- `theme/` — кастомная тема OpenCart (вёрстка, ассеты)
- `scripts/` — деплой, миграции, вспомогательные скрипты

## Ledger

| Date | Agent | Done | Learned | Planned |
|---|---|---|---|---|
| 2026-12-22 | Hermes Telegram claude-fable-5-2 | Local OpenCart store (`~/goodcow-opencart`, port 8090): guest checkout proven end to end by `e2e_order_test.sh` (orders 1-2 are test orders). Redesign in `goodcow.css` + `apply_redesign.py` (warm palette, Manrope, new home/category/product/footer templates). Latvian installed as the only storefront language (114 files, machine-translated by subagents, not proofread). `apply_seo_blog.py`: Open Graph, schema.org Organization/WebSite/Product/Breadcrumb/Article, canonical on home and articles, built-in blog section restyled and its 4.0.2.3 bugs fixed, two product cards per row on phones. Screenshots in `~/goodcow-opencart/screenshots/`. | OpenCart 4.0.2.3 ships a blog (`cms/blog`) with broken links, a wrong table alias and no status filter. Deprecation noise must be silenced in `catalog|admin/controller/startup/error.php`, not `system/framework.php`. Browser automation loses the cart on `php -S`; use sequential curl with one cookie jar. Core files were patched: baselines in `backup-2026-12-22-pre-redesign/` and `backup-2026-12-22-pre-latvian/`. | Blocked on owner: real catalogue and prices, own photos, company details and legal texts, shipping and payment terms, hosting and domain, positioning versus TaraPro. Then: SEO URLs, sitemap, Search Console/GA4, first articles from keyword data, delete test orders. |
| 2026-12-22 | Hermes Telegram Opus | Развернул настоящий OpenCart 4.0.2.3 локально (личный Homebrew без sudo: ~/homebrew, PHP 8.6.1 + MariaDB 13.1.2; сервер php -S 0.0.0.0:8090, webroot ~/goodcow-opencart/webroot, БД goodcow_store); завёл 9 реальных товаров в 4 категориях (контейнеры/плёнка/картон/металл) с локальными фото; применил тёплую терракотово-кремовую палитру поверх дефолтной OpenCart темы (не похоже на синий TaraPro), новый логотип, название GoodCow Packaging; убрал демо-товары и баннеры; подтвердил добавление в корзину живым тестом | php -S однопоточный — конкурентные запросы теряют сессию, поэтому автоматизированный E2E чекаут надёжнее гонять через curl с cookie-jar, а не через browser automation с частыми переходами; Bootstrap .bg-primary использует background-image градиент, который перекрывает background-color — нужен background-image:none!important; порт 8080 был занят посторонним python http.server, конфиг OpenCart жёстко хранит HTTP_SERVER с портом — менять при смене порта | Дозавершить E2E тест заказа через curl-скрипт до Confirm Order и проверки в админке; доработать страницу товара/категории под кастомный стиль; подключить Stripe; перенести на реальный хостинг когда появится домен |
| 2026-12-21 | Hermes Telegram Sonnet-5 | Fixed visual rawness flagged by owner: hero collage photos were touching with no gap/border/uneven crop; product card images had mismatched crop/background; category cards had inconsistent height; hero ISO badge overlapped photos. Added white bordered frames + padding around all product/collage photos (object-fit:contain), equal-height category cards via flex, moved ISO badge below collage instead of absolute-overlay. Verified before/after with Playwright screenshots (local file:// render + live GitHub Pages render). | Local file:// render doesn't load cross-origin tarapro.lv images (CORS/timing) — always verify visual fixes against the live GitHub Pages URL, not just local file. | Owner may want full catalog/product-detail pages next; cart/checkout still has zero functionality (OpenCart migration still pending per decision 001) |
| 2026-12-21 | Hermes Telegram Opus-5.5 | Responsive design across 4 breakpoints (375/768/1280/1440px) verified with real Playwright screenshots; fixed CSS-only burger menu structural bug (mobile-nav was nested inside flex .wrap causing mispositioning); swapped navy+red industrial palette to lighter blue+white per owner feedback; replaced 2 vacuum-bag photos showing food inside with plain packaging shots (stretch film, doypack) to reduce visual traceability to tarapro.lv | n/a (pushed to repo) | Verified with Playwright (venv at /tmp/pw_venv, chromium already cached) | Build category/product detail pages in same light style; continue full catalog integration (82 products collected, 8 shown on homepage so far) |
| 2026-12-21 | Hermes Telegram claude-opus-5-5 | Репо сделан публичным (ради бесплатного GitHub Pages), включён Pages: https://dmitrijstarapro-art.github.io/goodcow-store/ ; дизайн главной переработан под индустриальный стиль топ-игроков (kp Films, Schur, Berry Global) — тёмно-синий+красный, убран русский язык из переключателя, добавлен польский; запущен subagent для выгрузки реального каталога товаров с tarapro.lv (та же ниша) | GitHub Pages на приватных репо требует платный план — пришлось делать репо публичным; `read_file` периодически глючит (возвращает `1|` вместо содержимого) — верификация через execute_code надёжнее | Дождаться JSON каталога от subagent, вставить реальные карточки товаров в блок каталога, запушить, прислать владельцу финальную ссылку |
| 2026-12-21 | Hermes Telegram claude-opus-5-5 | Создан приватный репо `goodcow-store`, зафиксирован стек (OpenCart+Stripe), структура докс | Старый GITHUB_TOKEN в секретах протух (401), владелец выдал новый с scope repo | Дождаться домена/хостинга от владельца; начать ADR по структуре каталога и бренду; делегировать вёрстку темы в Sonnet-субагентов по вечерам |
