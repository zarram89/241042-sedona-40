# Sedona — Седона

Учебный двухстраничный сайт туристического направления. Дополнительная работа в портфолио frontend-разработчика: семантическая HTML-вёрстка, CSS Grid, Flexbox и оформление элементов интерфейса по учебному макету.

[Live Demo](https://zarram89.github.io/241042-sedona-40/) · [Каталог гостиниц](https://zarram89.github.io/241042-sedona-40/catalog.html)

[![Главная Sedona с панорамой и первым разделом о городе](docs/screenshots/home.webp)](docs/screenshots/home.webp)

[Скриншот каталога гостиниц](docs/screenshots/catalog.webp)

Кадры сняты в Chrome на GitHub Pages из версии `54f9b4e`. Главная и каталог открылись по HTTPS, на главной проверены открытие окна поиска и закрытие по Escape.

## Возможности

- Главная с преимуществами города, услугами, формой подписки и модальным окном поиска гостиниц.
- Каталог с четырьмя карточками отелей, интерфейсом фильтрации, сортировки и пагинации.
- Сетки на CSS Grid и Flexbox, локальные шрифты PT Sans (WOFF2), декоративные элементы и стилизованные состояния элементов.
- Открытие и закрытие модального окна поиска через JavaScript, включая клавишу Escape.
- HTML-формы с учебным обработчиком HTML Academy.

## Технологии и структура

| Файл или каталог | Назначение |
| --- | --- |
| [index.html](index.html) | Главная страница |
| [catalog.html](catalog.html) | Каталог гостиниц |
| [styles/styles.css](styles/styles.css) | Оформление и сетки |
| [scripts/script.js](scripts/script.js) | Модальное окно |
| `images/`, `fonts/` | Графика и локальные шрифты |

HTML, CSS, CSS Grid, Flexbox, JavaScript, GitHub Pages.

## Локальный запуск

Сборка и установка npm-зависимостей не требуются.

```bash
git clone https://github.com/zarram89/241042-sedona-40.git
cd 241042-sedona-40
python -m http.server 8000
```

Откройте `http://localhost:8000/` или `http://localhost:8000/catalog.html`.

## Ограничения

Вёрстка рассчитана на фиксированную ширину: контейнер 1200 px, минимальная ширина body 1280 px. Адаптивность не заявляется. Каталог демонстрирует интерфейс, а не систему бронирования; формы используют учебный сервис. Формы в браузерной проверке не отправлялись.

## Авторство

Учебный проект [HTML Academy](https://htmlacademy.ru/intensive/htmlcss).

- Студент: [Рамиль Зарипов](https://up.htmlacademy.ru/htmlcss/40/user/241042).
- Наставник: [Евгения Подопригора](https://htmlacademy.ru/profile/id2387199).
- [Оригинальный учебный README](https://github.com/zarram89/241042-sedona-40/blob/ef87dccc6db99c9f464cabb078f4c97a8aba9f99/Readme.md).

Оригинальные исходники, дизайн и история разработки сохранены.

## GitHub About

Предлагаемое описание: «Седона — учебный сайт на HTML, CSS Grid и Flexbox: главная, каталог гостиниц и модальное окно».

Topics: `html`, `css`, `css-grid`, `flexbox`, `javascript`, `html-academy`, `github-pages`.
