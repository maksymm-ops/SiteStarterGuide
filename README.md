# Site Starter Guide

Русская памятка по двум пакам для Claude Code и Codex: **Site Starter** (сайты в коде: по Figma, скриншоту или брифу) и **Light** (дизайн в Figma и проекты без кода). Какой пак взять, сценарии работы и готовые промпты.

**Открыть гайд:** https://maksymm-ops.github.io/SiteStarterGuide/

## Как обновлять

1. Измени `codex-nextjs-site-starter-guide-ru.md` — это основной текст гайда.
2. Установи зависимости сборщика: `python -m pip install -r requirements.txt`.
3. Выполни `python build-starter-faq.py`. Он обновит `index.html`.
4. Проверь страницу, сохрани изменения коммитом и отправь в ветку `main`.
   GitHub Pages опубликует обновление по прежней ссылке.

Для просмотра готового гайда Python не нужен. Для локальной проверки можно
выполнить `python -m http.server 8767 --bind 127.0.0.1` и открыть
http://127.0.0.1:8767/.

## Файлы

- `index.html` — готовая главная страница со встроенными стилями и шрифтами.
- `codex-nextjs-site-starter-guide-ru.md` — исходный текст.
- `starter-faq-template.html` — оформление и поведение FAQ.
- `build-starter-faq.py` — сборщик страницы из текста и шаблона.
- `assets/feather/` — исходные иконки Feather и их лицензия MIT.

Паки: [site-starter-max-edition-claude](https://github.com/maksymm-ops/site-starter-max-edition-claude) (приватный, на основе [стартера Маиса](https://github.com/maisjandesign/codex-nextjs-site-starter)) и [light-starter](https://github.com/maksymm-ops/light-starter).
Это отдельная памятка, а не копия паков.
