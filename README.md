# Чайная лавка «Листок» — kr2-bootstrap-shop

## Контрольная работа №2

**Тема:** «CSS-фреймворки: разработка интерфейса на Bootstrap или альтернативном CSS-фреймворке».

Отдельная реализация интернет-магазина китайского чая «Листок» на базе **Bootstrap 5.3.8** (локальное подключение без CDN) с точечной настройкой оформления через `css/custom.css`.

- **Студент:** Липецкий Алексей
- **Группа:** ЭФБО-06-25
- **Дисциплина:** Фронтенд и бэкенд разработка, 3 семестр, 2026/2027 уч. год

## Ссылки

- Репозиторий: https://github.com/FaseBan/kr2-bootstrap-shop
- GitHub Pages: https://faseban.github.io/kr2-bootstrap-shop/

## Используемый фреймворк

Bootstrap 5.3.8.

## Подключение Bootstrap

В проекте Bootstrap подключён **локально** (без CDN). Скомпилированные файлы фреймворка размещены в папке `vendor/bootstrap/`:

- `vendor/bootstrap/css/bootstrap.min.css` — стили фреймворка (подключается первым в `<head>`);
- `css/custom.css` — пользовательские стили поверх Bootstrap (подключается после `bootstrap.min.css` для переопределения переменных и точечной настройки);
- `vendor/bootstrap/js/bootstrap.bundle.min.js` — скрипты интерактивных компонентов (navbar, modal, carousel, accordion, tabs, offcanvas, dismissible alert).

## Структура проекта

```
kr2-bootstrap-shop/
├── index.html          # главная: navbar, alert, hero + carousel, преимущества, популярные товары, FAQ accordion, modal
├── catalog.html        # каталог: breadcrumb, offcanvas-фильтры, сетка карточек, badges, pagination
├── product.html        # карточка товара: carousel, выбор фасовки, tabs (характеристики/описание/заваривание), table, modal
├── order.html          # форма заявки: form-control, form-select, input-group, form-check, alert, modal условий
├── contacts.html       # [доп.] контакты, схема проезда, форма обратной связи
├── css/
│   └── custom.css      # точечные фирменные стили поверх Bootstrap
├── vendor/
│   └── bootstrap/
│       ├── css/bootstrap.min.css
│       └── js/bootstrap.bundle.min.js
├── images/             # SVG-иллюстрации, логотип, favicon, схема проезда
├── README.md
└── .gitignore
```

## Реализованные компоненты Bootstrap

- **Сетка:** `container`, `row`, `col-12`, `col-md-*`, `col-lg-*`, `col-xl-*`, `g-*`, `gx-*`, `gy-*`;
- **Навигация:** `navbar` с адаптивным сворачиванием (`navbar-toggler`, `collapse navbar-collapse`), `breadcrumb`;
- **Карточки и кнопки:** `card`, `btn`, `btn-primary`, `btn-outline-primary`, `btn-group`, `btn-check`;
- **Значки и сообщения:** `badge`, `alert`, `alert-dismissible fade show`;
- **Формы:** `form-control`, `form-select`, `input-group` (`input-group-text`), `form-check`, `form-switch`;
- **Модальные окна:** `modal` (быстрая заявка на главной, «Купить в 1 клик» на странице товара, условия акций на странице заявки);
- **Дополнительные компоненты:** `carousel`, `accordion`, `nav-tabs` + `tab-content`, `offcanvas-lg`, `pagination`, `list-group`, `table-responsive`.

## Самостоятельные доработки

1. **Локальное подключение Bootstrap 5.3.8** в `vendor/bootstrap/` — проект полностью работает офлайн без зависимости от CDN.
2. **Дополнительная страница** `contacts.html` с реквизитами, схемой проезда и формой обратной связи.
3. **Расширенный набор интерактивных Bootstrap-компонентов:** карусель (`carousel`) в hero и галерее товара, аккордеон (`accordion`) для FAQ, вкладки (`nav-tabs`) на странице товара, выдвижная панель фильтров (`offcanvas-lg`) для мобильных экранов в каталоге, пагинация (`pagination`) и закрываемый баннер (`alert-dismissible`).
4. **Фирменное оформление в `css/custom.css`** через переопределение CSS-переменных Bootstrap (`--bs-primary`, `--bs-body-bg`, `--bs-link-color`) без дублирования стандартных правил фреймворка.
5. **Улучшенный сценарий заявки:** выбор фасовки, `input-group` для телефона, e-mail, количества и промокода, модальное окно с условиями акций и пошаговая памятка в `list-group`.

## Как проверить проект

1. Открыть `index.html` в браузере (или перейти по ссылке GitHub Pages).
2. Проверить адаптивность в DevTools (`375px`, `768px`, `1200px`): перестроение карточек, сворачивание `navbar` в бургер-меню и открытие `offcanvas`-фильтров в каталоге.
3. Проверить интерактивные компоненты: переключение слайдов `carousel`, раскрытие `accordion` и вкладок `nav-tabs`, открытие и закрытие `modal`, закрытие `alert`.
