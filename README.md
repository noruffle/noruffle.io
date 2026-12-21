# noruffle.io

[Открыть сайт в ChatGPT Sites](https://noruffle-io.outergardenia8192.chatgpt.site) · [GitHub Actions](../../actions/workflows/pages.yml) · [Настройки Pages](../../settings/pages)

Для локального запуска скачай `index.html` и открой в браузере. Шрифты и изображения встроены. Настройки и библиотека хранятся в браузере отдельно для каждого адреса.

## Публикация

При каждом push в `main` GitHub Actions собирает артефакт `github-pages` с одним файлом `index.html`. Срок хранения — 7 дней. Версия в ChatGPT Sites обновляется отдельно.

Для публикации из личного приватного репозитория нужен GitHub Pro. Сайт GitHub Pages будет публичным, включая содержимое HTML. В Settings → Pages выбери GitHub Actions и запусти Run workflow. Если шаг deploy пропущен, задай переменную репозитория `ENABLE_PAGES` со значением `true` и повтори запуск.
