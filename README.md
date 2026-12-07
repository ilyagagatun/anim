# LOST.INI — R.I.P. sprite animation

Мини-сайт с одной зацикленной спрайтовой анимацией надгробия.
Используются только HTML и CSS — JavaScript не нужен.

## Структура

- `index.html` — главная страница
- `stylesheets/reset.css` — сброс базовых стилей
- `stylesheets/fonts.css` — место для подключения шрифтов
- `stylesheets/layout.css` — базовая раскладка
- `stylesheets/adaptive.css` — адаптив
- `stylesheets/animation.css` — зацикленная спрайтовая анимация
- `images/grave-sprite.png` — исходный спрайт из Figma

## Запуск локально

Открой `index.html` в браузере или запусти локальный сервер.

## Публикация на GitHub Pages

1. Создай GitHub-репозиторий и загрузи в него всё содержимое этой папки.
2. Открой Settings → Pages.
3. В разделе Build and deployment выбери Deploy from a branch.
4. Выбери ветку `main` и папку `/ (root)`, затем Save.
5. Дождись публикации — GitHub Pages покажет адрес сайта.

Анимация работает на CSS `@keyframes` + `steps(4)` и повторяется бесконечно.
