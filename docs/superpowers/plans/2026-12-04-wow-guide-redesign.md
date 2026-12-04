# Редизайн страницы гайда «Полевой журнал 2.0» — план реализации

> **Для исполнителя:** обязательный навык — `executing-plans` (работаю сама, задачи по порядку). Шаги отмечать чекбоксами.

**Цель:** превратить `wow/index.html` в тёплую «таверну»: текстурные материалы, огранённые рамки, угли в шапке, крупная читаемая типографика, спокойное движение.

**Архитектура:** страница остаётся одним файлом без сборки. Меняем три слоя по очереди: `<style>` (полностью новый), разметку оболочки (hero, секции, справочник) и инлайн-JS (главы, табы, счётчики, движение). Рантайм-контракт из спеки сохраняется, иначе отваливаются сохранение прогресса, поиск и навык `update-wow-forever-hunt`.

**Стек:** HTML + CSS (без препроцессоров) + vanilla JS. Проверка — headless Chrome и встроенный `qa/check.sh`.

**Спека:** `docs/superpowers/specs/2026-12-04-wow-guide-redesign-design.md`

## Глобальные ограничения

- Один файл, офлайн; никаких внешних шрифтов и картинок, все изображения — `data:` URI.
- `const CHARACTER_DATA` — ровно одно вхождение; маркеры `<!-- PLAN:*:START/END -->`, `#plan-craft-title`, `#plan-note`, `next_jump` не трогать.
- Не переименовывать: `.route`, `.character`, `.tools`, `.jump-search`, `.bhead` (отдельный узел), `.quest-sheet`, `.twocol`, `.prep`, `.dungeon h4`, `.dungeon .quests`, `.q`, `.qbody`, `.qtop`, `input[data-d][data-q]`, `.cnt`, `#plans`, `#b1…#b7`, `#timeline`, `#results` (внутри `#plans`), `#matches`, все `char-*`, `#char-professions` (внутри `<section>`).
- `localStorage['wowforever-route-v1']`, формат `d|q` — без изменений.
- Палитра тёплая: `#1a120e`, `#e3a85f`, `#f2d09a`, `#c8573a`, `#f4e7cd`, `#2a1e16`. Холодных оттенков нет.
- Тело текста ≥ 17px (на мобиле 16.5px), строка ≤ 74ch, тап-таргет ≥ 44px.
- Движение только `transform`/`opacity`; `prefers-reduced-motion` выключает всё.
- Прод не публикуется до отдельного «да» (задача 9).

## Фокус ревью

1. **Офлайн-открытие файла.** `file://` без сети: тултипы wowhead не подгружаются, картинки — `data:`. Страница обязана остаться читаемой и без внешнего скрипта.
2. **Отметка квеста из поиска.** Результаты — клоны строк внутри `#plans`; галочка должна сохраниться после перезагрузки.
3. **Сохранённый прогресс при загрузке.** Сто отмеченных квестов не должны одновременно «штамповаться».
4. **Скрытая вкладка/уход со страницы.** Canvas углей обязан остановить `rAF`, иначе телефон греется в кармане.
5. **`prefers-reduced-motion`.** Ни одной бесконечной анимации и ни одного reveal.

---

### Задача 1: фундамент, материалы и шапка

**Файлы:**
- Изменить: `wow/index.html` (блок `<style>`, `<header class="hero">`, новый инлайн-скрипт углей)
- Создать: `~/EmilyOpenCode/Work/qa/diag.js`, `~/EmilyOpenCode/Work/qa/check.sh`

**Интерфейсы:**
- Даёт дальше: токены `--bg --leather --paper --gold --ember --sage --ink --line --ease --dur-1..3`; классы `.shell`, `.plate`, `.sheet`, `.ornament`, `.hero`, `.hero-stats`; `<canvas id="embers">`.

- [ ] **Шаг 1: собрать диагностику.** `qa/diag.js` — скрипт, который после `load` (через 600 ms) собирает JSON: `clientWidth`, `scrollWidth`, наличие всех id из контракта, `document.querySelectorAll('.block').length === 7`, число `.q input`, ошибки `window.__errors`, затем печатает в `<pre id="DIAG">`. `qa/check.sh <width>` копирует страницу во временный файл, вставляет `diag.js` перед `</body>`, гоняет Chrome `--headless=new --dump-dom` и печатает содержимое `#DIAG`.

- [ ] **Шаг 2: снять базовые числа.** `bash qa/check.sh 1440` на текущей странице. Ожидается: `blocks=7`, id на месте, `errors=[]`. Числа запомнить — это база для сравнения.

- [ ] **Шаг 3: заменить `<style>` на новый фундамент.** Внутри одного `<style>`: токены, `*,*::before,*::after{box-sizing:border-box}`, `body` с очаговым градиентом, базовая типографика (`17px/1.62`, `max-width` через `--measure:70ch`), `.shell{width:min(100% - 2rem,82rem);margin-inline:auto}`, материалы `.plate` (кожа + зерно) и `.sheet` (пергамент + зерно + фаска), огранка из спеки §1b, `.ornament` — гравированная линейка с ромбом, hero и подвал. Текстуры — четыре `data:` URI с `feTurbulence` (paper 160×160, leather 220×220, wood, foil-градиент).

- [ ] **Шаг 4: новая разметка шапки.** `<header class="hero">` с крестом, кикером, `h1` (фольга через `background-clip:text`), лидом, `ul.hero-stats` из четырёх `li` с id-хуками `hero-level`, `hero-stage`, `hero-quests`, `hero-snapshot`, и `<canvas id="embers" aria-hidden="true">`. Старые `.stats` убрать.

- [ ] **Шаг 5: угли.** Отдельный инлайн-скрипт после разметки: один `rAF`, 42 частицы на десктопе / 18 при `matchMedia('(max-width: 40rem)')`, DPR ≤ 2, подъём 6–14 px/s, качание по синусу, мерцание; `IntersectionObserver` на hero и `visibilitychange` останавливают цикл; при `prefers-reduced-motion` — один статичный кадр и никакого `rAF`.

- [ ] **Шаг 6: проверка.** `bash qa/check.sh 1440` → `blocks=7`, `errors=[]`, `scrollWidth == clientWidth`. `bash qa/check.sh 360` то же. Скриншоты `Work/shots/t1-1440.png`, `t1-360.png` — глазами: шапка тёплая, зерно видно, текст читается.

- [ ] **Шаг 7: коммит.** `git add wow/index.html && git commit -m "wow: новый фундамент оформления и шапка-таверна"`.

---

### Задача 2: блок «Сейчас»

**Файлы:** `wow/index.html` (разметка секции `#now`, CSS).

**Интерфейсы:**
- Потребляет: токены и `.plate`/`.sheet` из задачи 1.
- Даёт: `#next-steps` (лист плана) и `<section class="character" id="now">` рядом; классы `.plan-group`, `.plan-lead`, `.char-ring`.

- [ ] **Шаг 1: разметка.** Секция `#now`: `<div class="grid-2">` → `section.sheet#next-steps` (внутренности с маркерами `PLAN:*` не меняются, добавляется класс `.plan-lead` первому пункту «Квесты») и `aside.plate.character#now` (портрет, имя, роль, пет, `details` со статами, `section` с `#char-professions`, дата снимка, армори).

- [ ] **Шаг 2: CSS.** Две колонки `minmax(0,1.7fr) minmax(0,1fr)`, `gap:1rem`; `.plan-group` — строки 56px с золотой нитью слева, открытая группа получает фон `--paper-2`; `.plan-lead` — плашка `--ember` с отступом и `font-size:1.02rem`; кольцо уровня вокруг портрета через `conic-gradient` от `--sage` к `--gold`.

- [ ] **Шаг 3: проверка.** `bash qa/check.sh 1440`: `#char-level` = 28, `.plan-group` = 4, текст плана не обрезан. Скриншот `t2-1440.png`.

- [ ] **Шаг 4: коммит** `wow: блок «Сейчас» — план и карточка персонажа`.

---

### Задача 3: «Маршрут» и прилипающая панель

**Файлы:** `wow/index.html` (разметка `#route`, CSS, скрипт).

**Интерфейсы:**
- Потребляет: `#timeline`, `#route-progress`, `#route-level` (id не меняются).
- Даёт: `<nav class="route">` внутри `#route`, `#topbar` с `#topbar-stage` и `#topbar-quests`.

- [ ] **Шаг 1: разметка.** Секция `#route` (заголовок «Маршрут», `nav.route` с `ol#timeline`, под ним `#route-level` и `#route-progress`), плюс `<div class="topbar" id="topbar" hidden>` с уровнем, этапом и счётчиком.

- [ ] **Шаг 2: CSS ленты.** Горизонтальная лента на десктопе, вертикальная на мобиле; узел 28px, пройденный — `--sage` с заливкой, текущий — `--ember` с кольцом, будущий — контур `--line`; соединительная линия — `1px` с градиентом.

- [ ] **Шаг 3: скрипт.** `IntersectionObserver` на `.hero`: когда он ушёл — `topbar.hidden = false` + класс `.is-shown` (translateY), вернулся — наоборот. Пишем в `#topbar-stage` текст текущего этапа из `stages[currentIndex]`.

- [ ] **Шаг 4: проверка.** `bash qa/check.sh 1440` с параметром `scroll=1200` (diag прокручивает страницу и ждёт 400 ms): `topbar.visible=true`. Без прокрутки — `false`.

- [ ] **Шаг 5: коммит** `wow: лента маршрута и прилипающая панель`.

---

### Задача 4: «Главы» — карточка, табы, поиск

**Файлы:** `wow/index.html` (разметка `#chapters`, CSS, скрипт `stages`/`showStage`/`showSearch`).

**Интерфейсы:**
- Потребляет: `.block`, `.bhead`, `.quest-sheet`, `.twocol`, `.prep`, `.dungeon`, `.q` — структура та же.
- Даёт: `.chapter-head` (номер, диапазон, бейдж) внутри `.block`; `#hero-quests` получает глобальный счётчик.

- [ ] **Шаг 1: разметка секции.** `<section id="chapters">`: шапка с `h2`, `form#quest-search.tools` (переносится целиком, `hidden` сохраняется), `a.jump-search`, `label#onlyleft`, затем `div#plans` со всеми `.block` и `#results` **внутри**.

- [ ] **Шаг 2: карточка главы.** В `stages.map` вместо `stage.append(head, sub, tabs…)` собираем `.chapter-head` (номер `01`, диапазон `24–27`, бейдж «пройден/текущий/предстоит») и оборачиваем его вместе с табами в `div.chapter-body`; сам `.block` получает класс `.chapter` и остаётся тем узлом, которому ставится `hidden`.

- [ ] **Шаг 3: табы.** `selectTab` ставит класс `.is-active` вместо `panel.hidden` (ARIA сохраняется); индикатор — `span.tab-ink` с `transform:scaleX()`.

- [ ] **Шаг 4: строки квестов.** `.q` — минимум 52px, чекбокс 22px, заголовок 17px; спаркласс `.q__spark` из 10 `<i>` с `--a` (углы 0…324°), играет только на `change`.

- [ ] **Шаг 5: счётчики.** В `refresh()` суммируем `done` по всем этапам и пишем `«выполнено N из 238»` в `#hero-quests`; в `#topbar-quests` — то же число.

- [ ] **Шаг 6: проверка.** `bash qa/check.sh 1440`: `tabs=3`, `questRows=…`, смена таба через синтетический клик в diag даёт `activeTab=1`. Поиск «Разжать» даёт `matches=1`; галочка в результате сохраняется в `localStorage` (diag читает ключ).

- [ ] **Шаг 7: коммит** `wow: главы — карточка, табы и поиск`.

---

### Задача 5: «Справочник»

**Файлы:** `wow/index.html` (перенос блоков, CSS).

**Интерфейсы:**
- Потребляет: существующие `#hunter`, `#craft`, `#talents`, `#rules`, `#mechanics`, `#evidence`, `#skipped`, `#sources`.
- Даёт: `<div class="stack">` с полноширинными панелями; таланты — во всю ширину, их инлайн-стили не трогаем.

- [ ] **Шаг 1: перенос.** В `#reference`: `details#talents` (во всю ширину), затем `#hunter` (внутри `.cols-3`), `#craft` (внутри `.cols-2`), затем `#rules`, `#mechanics`, `#skipped`, `#evidence`, `#sources` свернутыми панелями.

- [ ] **Шаг 2: CSS.** Панель — `.plate` с `.ornament`-заголовком, `summary` 56px, шеврон; таблицы внутри — `font-size:15.5px`, `border-collapse`, зебра через `--paper-2`.

- [ ] **Шаг 3: проверка.** `bash qa/check.sh 1440`: `#talents` ширина ≥ 700px, все пять appendix-панелей на месте, скриншот `t5-1440.png`.

- [ ] **Шаг 4: коммит** `wow: справочник полноширинными панелями`.

---

### Задача 6: движение

**Файлы:** `wow/index.html` (CSS-переходы, скрипт).

**Интерфейсы:**
- Потребляет: `#embers`, `.q`, `.tab-panel`, `.chapter`, `#next-steps`.
- Даёт: `.is-hydrating` на `<html>`, `.reveal`/`.is-in`, `.seal` на закрытом подземелье.

- [ ] **Шаг 1: гидратация.** Перед первым `refresh()` ставим `documentElement.classList.add('is-hydrating')`, снимаем в `requestAnimationFrame` — CSS в этом состоянии глушит переходы `.q`.

- [ ] **Шаг 2: reveal.** `IntersectionObserver` с `threshold:.12` навешивает `.reveal` на `.sheet`, `.plate`, `.chapter` (кроме активной), `footer` — только если элемент ещё ниже вьюпорта; при появлении `.is-in`.

- [ ] **Шаг 3: печать.** Когда `allDone` у подземелья — на карточку в списке подземелий добавляется `.seal` (восковой кружок с `scale(1.3)→1` 420ms и кольцом).

- [ ] **Шаг 4: свечи.** Два радиальных пятна на фоне с `@keyframes candle` 9s и 11s, `opacity .92↔1`; в `prefers-reduced-motion` — статично.

- [ ] **Шаг 5: проверка.** `bash qa/check.sh 1440 reduced=1`: `animated=0`, `revealHidden=0`. Без флага: `animated>0`, при этом `is-hydrating` снят к моменту проверки.

- [ ] **Шаг 6: коммит** `wow: движение — reveal, штампы, свечи`.

---

### Задача 7: мобильный и доступность

**Файлы:** `wow/index.html` (media queries, мелочи разметки).

- [ ] **Шаг 1: 360 px.** `bash qa/check.sh 360`: `scrollWidth == clientWidth`, `minTap >= 44`, шрифт тела 16.5px, лента этапов — горизонтальный скролл со snap.

- [ ] **Шаг 2: 768 px.** `bash qa/check.sh 768`: колонки схлопываются в одну, ничего не обрезано.

- [ ] **Шаг 3: фокус и контраст.** `:focus-visible` 2px `--gold`; замер по скриншоту: `--ink` на бумаге ≥ 10:1 с учётом зерна.

- [ ] **Шаг 4: коммит** `wow: мобильная вёрстка и доступность`.

---

### Задача 8: приёмка

- [ ] **Шаг 1: `node --check`** по трём инлайн-скриптам; `bash qa/check.sh 1440` и `360` без ошибок, `blocks=7`.
- [ ] **Шаг 2: совместимость с публикацией.** На копии страницы прогнать `inject.py` с `Work/collected.json` и `Work/plan.linked.json`: карточка и четыре группы вставляются, маркеры целы, диф только в ожидаемых местах.
- [ ] **Шаг 3: скриншоты** 360 / 768 / 1440 в `Work/shots/final-*.png` и показать Антону.
- [ ] **Шаг 4: стоп.** Публикация — задача 9, только после явного «давай на прод».

### Задача 9: публикация (после согласия)

- [ ] **Шаг 1:** `bash ~/.config/opencode/skills/update-wow-forever-hunt/scripts/site-publish.sh <sha прода>`.
- [ ] **Шаг 2:** `git cat-file blob HEAD:wow/index.html | shasum -a 256` совпадает с живым файлом; коды `/wow/ 200`, `/wow/content 401` проверяются с сервера.
