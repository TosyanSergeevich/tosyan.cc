# OMP: реализация варианта 1 — «полевая заметка» вместо панели в сайдбаре

Файл: `wow/index.html` в этом репозитории. Работать только с ним, страницу на сервер не выкладывать, Caddy не трогать.

## Что сделать

1. Перенести `<section class="paper" id="next-steps">` из `<aside class="sidebar">` в основной поток — первым блоком внутри `<div class="journal-center">`, перед `<div class="stages paper" id="plans">`. Сайдбар остаётся с тремя прежними панелями (профессии/советы/ремесло), без «пустой ленты» внизу.
2. Оставить открытой только группу «Квесты»; «Снаряжение», «Ремесло» и «Чего не делать» — свёрнуты.
3. На десктопе блок должен использовать ширину центральной колонки: четыре группы читаются как 2×2 сетка (или две колонки внутри блока), длинные английские названия предметов не должны ломаться в узкую ленту. На 390 px — одна колонка, без горизонтальной прокрутки.
4. Генератор содержимого не должен зависеть от вёрстки: разметка групп статична, списки обновляются по маркерам. Контракт (обязателен, его ждут скрипты `scripts/inject.py` этой же команды):

```html
<section class="paper plan-note" id="next-steps" aria-labelledby="next-steps-title">
  <span class="section-mark">Свежий план · собирается при обновлении карточки</span>
  <h2 id="next-steps-title">Что делать дальше</h2>
  <div class="field-grid plan-grid">
    <details class="rule" data-plan="quests" open>
      <summary>Квесты</summary>
      <ul>
<!-- PLAN:quests:START -->
<!-- PLAN:quests:END -->
      </ul>
    </details>
    <details class="rule" data-plan="gear">
      <summary>Снаряжение</summary>
      <ul>
<!-- PLAN:gear:START -->
<!-- PLAN:gear:END -->
      </ul>
    </details>
    <details class="rule" data-plan="craft">
      <summary>Ремесло · <span id="plan-craft-title">Кожевничество 89 / 150</span></summary>
      <ul>
<!-- PLAN:craft:START -->
<!-- PLAN:craft:END -->
      </ul>
    </details>
    <details class="rule" data-plan="avoid">
      <summary>Чего не делать</summary>
      <ul>
<!-- PLAN:avoid:START -->
<!-- PLAN:avoid:END -->
      </ul>
    </details>
  </div>
  <p class="muted" id="plan-note"></p>
</section>
```

Между маркерами — только `<li>…</li>`. Внутри пунктов допустимы `<b>` и ссылки `<a href="https://www.wowhead.com/forever/…" data-wowhead="…&domain=forever">…</a>`: hover-подсказки через `tooltips.js` должны работать в новом месте так же, как сейчас.

## Нельзя ломать

- ключи localStorage `wowforever-route-v1` и формат `d|q`, счётчики «выполнено N из M»;
- `#timeline`, якоря этапов `data-from`/`data-to`, кнопки `/way`;
- картинки как `data:` URI;
- подключение `https://wow.zamimg.com/js/tooltips.js` и `whTooltips`;
- одну страницу без сборки: правки только внутри `wow/index.html`.

## Проверка перед сдачей

- `node --check` для inline-скриптов;
- рендер на 1440 px: правая колонка не заканчивается заметно ниже основного потока, блок плана виден сразу после карточки персонажа, ссылки кликабельны;
- рендер на 390 px: нет горизонтальной прокрутки, аккордеоны раскрываются;
- скриншоты обеих ширин приложить в отчёт.
