---
metaTitle: "Declarative Shadow DOM в JavaScript — полный гайд"
metaDescription: "Declarative Shadow DOM — как использовать shadowrootmode в HTML, зачем он нужен для SSR и Web Components, примеры на JavaScript."
author: "Антон Ларичев"
title: "Declarative Shadow DOM в JavaScript"
preview: "Declarative Shadow DOM позволяет определять инкапсулированное дерево прямо в HTML без JavaScript — незаменим для SSR и Web Components."
---

## Что такое Shadow DOM и зачем он нужен

Shadow DOM — стандартная браузерная технология, позволяющая изолировать часть DOM-дерева вместе с её стилями от остального документа. Благодаря этой изоляции компонент получает собственное пространство имён: его стили не «вытекают» наружу, а внешние стили не проникают внутрь.

Классический способ создать Shadow DOM — JavaScript:

```javascript
const host = document.querySelector('.my-widget');
const shadow = host.attachShadow({ mode: 'open' });
shadow.innerHTML = `
  <style>
    p { color: crimson; }
  </style>
  <p>Привет из Shadow DOM</p>
`;
```

Этот подход прекрасно работает в браузере, но у него есть принципиальное ограничение: Shadow DOM создаётся **только после выполнения скрипта**. Если страница рендерится на сервере (SSR) и HTML приходит по сети без JavaScript, теневого дерева попросту нет — до момента гидратации пользователь видит «голый» контент.

## Declarative Shadow DOM: декларативный подход

Declarative Shadow DOM (DSD) решает эту проблему: он позволяет описать теневое дерево прямо в HTML с помощью элемента `<template>` со специальным атрибутом `shadowrootmode`. Браузер парсит такую разметку и создаёт Shadow Root **без единой строки JavaScript**, ещё во время первоначального разбора документа.

Спецификация была стандартизована в рамках HTML Living Standard и поддерживается во всех современных браузерах начиная с 2023 года.

## Синтаксис

Основная конструкция выглядит так:

```html
<my-card>
  <template shadowrootmode="open">
    <style>
      :host {
        display: block;
        border: 1px solid #ddd;
        border-radius: 8px;
        padding: 16px;
        font-family: sans-serif;
      }
      h2 { margin: 0 0 8px; }
    </style>
    <h2><slot name="title">Заголовок</slot></h2>
    <p><slot>Содержимое карточки</slot></p>
  </template>

  <span slot="title">Новость дня</span>
  Текст новости отображается здесь.
</my-card>
```

Когда браузер встречает `<template shadowrootmode="open">`, он:

1. Создаёт Shadow Root с `mode: 'open'` на родительском элементе (`<my-card>`).
2. Переносит содержимое `<template>` в это теневое дерево.
3. Удаляет элемент `<template>` из light DOM.

Всё это происходит синхронно при парсинге — никаких скриптов не требуется.

### Значения атрибута shadowrootmode

| Значение | Поведение |
|---|---|
| `open` | Shadow Root доступен через `element.shadowRoot` |
| `closed` | `element.shadowRoot` возвращает `null`, теневое дерево скрыто от внешнего JS |

```html
<!-- Закрытый Shadow Root -->
<secure-widget>
  <template shadowrootmode="closed">
    <p>Этот контент недоступен снаружи через shadowRoot</p>
  </template>
</secure-widget>
```

## Слоты в Declarative Shadow DOM

Слоты работают точно так же, как в императивном Shadow DOM:

```html
<user-profile>
  <template shadowrootmode="open">
    <style>
      .avatar {
        width: 64px;
        height: 64px;
        border-radius: 50%;
        object-fit: cover;
      }
      .info { margin-left: 12px; }
    </style>
    <div style="display:flex;align-items:center">
      <slot name="avatar">
        <img class="avatar" src="/default-avatar.png" alt="Avatar">
      </slot>
      <div class="info">
        <strong><slot name="name">Аноним</slot></strong>
        <p><slot name="bio"></slot></p>
      </div>
    </div>
  </template>

  <img slot="avatar" class="avatar" src="/users/42.jpg" alt="Иван">
  <span slot="name">Иван Петров</span>
  <span slot="bio">Frontend-разработчик, люблю TypeScript</span>
</user-profile>
```

Содержимое `slot="avatar"` и `slot="name"` из light DOM проецируется в соответствующие `<slot>` теневого дерева.

## Зачем это нужно: SSR и производительность

Главное преимущество DSD — **совместимость с серверным рендерингом**. Рассмотрим сценарий:

1. Сервер формирует HTML со встроенными `<template shadowrootmode>` и отдаёт его клиенту.
2. Браузер парсит HTML и немедленно строит Shadow DOM — контент виден пользователю ещё до загрузки JavaScript.
3. Скрипты загружаются и «гидратируют» компонент: добавляют обработчики событий, подписки, логику.

Без DSD шаг 2 невозможен: теневое дерево появится только после гидратации, то есть пользователь увидит «вспышку нестилизованного контента» (FOUC).

```html
<!-- Сервер отдаёт этот HTML -->
<!DOCTYPE html>
<html>
<head><title>Новости</title></head>
<body>
  <news-card>
    <template shadowrootmode="open">
      <style>
        :host { display:block; padding:16px; background:#f9f9f9; }
        h3 { color:#333; }
      </style>
      <h3><slot name="title"></slot></h3>
      <slot></slot>
    </template>

    <span slot="title">Заголовок новости с сервера</span>
    <p>Текст новости полностью отрендерен на сервере.</p>
  </news-card>

  <script src="/bundle.js" defer></script>
</body>
</html>
```

Компонент отображается корректно даже при медленном интернете или отключённом JavaScript.

## Работа с Declarative Shadow DOM в JavaScript

### Доступ к Shadow Root

Для открытого Shadow Root доступ не изменился:

```javascript
const widget = document.querySelector('my-card');
console.log(widget.shadowRoot); // ShadowRoot {mode: 'open', ...}

// Можно читать и изменять теневое дерево
const heading = widget.shadowRoot.querySelector('h2');
heading.textContent = 'Новый заголовок';
```

### Гидратация Web Components

Когда элемент определён как Custom Element, браузер вызывает конструктор уже после того, как DSD создал Shadow Root. Нужно учитывать, что `attachShadow()` в этом случае вызовет ошибку — Shadow Root уже существует:

```javascript
class MyCard extends HTMLElement {
  constructor() {
    super();
    // НЕ вызываем attachShadow() — Shadow Root уже создан через DSD
    // this.attachShadow({ mode: 'open' }); // Error: shadow root already exists
  }

  connectedCallback() {
    // shadowRoot уже доступен
    const title = this.shadowRoot.querySelector('slot[name="title"]');
    this.shadowRoot.addEventListener('slotchange', () => {
      console.log('Слот изменился');
    });
  }
}

customElements.define('my-card', MyCard);
```

Чтобы безопасно работать с обоими сценариями (с DSD и без него), используют проверку:

```javascript
class MyCard extends HTMLElement {
  constructor() {
    super();
    // Создаём Shadow Root только если его ещё нет (не было DSD)
    if (!this.shadowRoot) {
      this.attachShadow({ mode: 'open' });
      this.shadowRoot.innerHTML = this.getTemplate();
    }
  }

  getTemplate() {
    return `
      <style>:host { display: block; }</style>
      <h2><slot name="title"></slot></h2>
      <slot></slot>
    `;
  }
}

customElements.define('my-card', MyCard);
```

### Клонирование компонентов с DSD

При клонировании элемента с DSD через `cloneNode(true)` теневое дерево **не копируется** автоматически. Это намеренное поведение спецификации:

```javascript
const original = document.querySelector('my-card');
const clone = original.cloneNode(true);
// clone.shadowRoot === null — Shadow Root не клонируется
document.body.appendChild(clone);
```

Для корректного клонирования нужно либо использовать HTML-сериализацию, либо вручную пересоздавать Shadow Root в клоне.

## Атрибут shadowrootdelegatesfocus

DSD поддерживает атрибут `shadowrootdelegatesfocus`, аналогичный опции `delegatesFocus` в `attachShadow()`:

```html
<custom-input>
  <template shadowrootmode="open" shadowrootdelegatesfocus>
    <style>
      :host(:focus-within) {
        outline: 2px solid dodgerblue;
        border-radius: 4px;
      }
    </style>
    <input type="text" placeholder="Введите текст">
  </template>
</custom-input>
```

Когда `delegatesFocus` включён, клик по любой не фокусируемой части хоста перенаправляет фокус на первый фокусируемый элемент теневого дерева.

## Поддержка браузеров

Declarative Shadow DOM поддерживается во всех современных браузерах:

- Chrome/Edge — с версии 111 (март 2023)
- Safari — с версии 16.4 (март 2023)
- Firefox — с версии 123 (февраль 2024)

Для старых браузеров существует полифил от Google:

```html
<script>
// Полифил для браузеров без поддержки DSD
(function attachShadowRoots(root) {
  root.querySelectorAll('template[shadowrootmode]').forEach(template => {
    const mode = template.getAttribute('shadowrootmode');
    const shadowRoot = template.parentNode.attachShadow({ mode });
    shadowRoot.appendChild(template.content);
    template.remove();
    attachShadowRoots(shadowRoot);
  });
})(document);
</script>
```

Скрипт нужно запустить до гидратации компонентов.

## Вложенные Shadow DOM

DSD поддерживает произвольную вложенность теневых деревьев:

```html
<outer-component>
  <template shadowrootmode="open">
    <style>:host { display: block; padding: 20px; border: 2px solid navy; }</style>
    <p>Внешний Shadow DOM</p>

    <inner-component>
      <template shadowrootmode="open">
        <style>:host { display: block; padding: 10px; border: 2px dashed crimson; }</style>
        <p>Вложенный Shadow DOM</p>
      </template>
    </inner-component>
  </template>
</outer-component>
```

Каждый уровень полностью инкапсулирован: стили внешнего компонента не проникают во внутренний и наоборот.

## Ограничения

**Только один Shadow Root на элемент.** Нельзя иметь два `<template shadowrootmode>` на одном хосте — второй будет проигнорирован.

**Нет динамического парсинга.** `innerHTML` не обрабатывает `<template shadowrootmode>` — только нативный HTML-парсер браузера:

```javascript
// Это НЕ создаст DSD — innerHTML использует другой парсер
document.body.innerHTML = `
  <my-widget>
    <template shadowrootmode="open">
      <p>Не сработает</p>
    </template>
  </my-widget>
`;

// Правильно — использовать setHTMLUnsafe() (если доступно)
// или createContextualFragment() через Range
const range = document.createRange();
range.setStart(document.body, 0);
const fragment = range.createContextualFragment(`
  <my-widget>
    <template shadowrootmode="open">
      <p>Работает через Range API</p>
    </template>
  </my-widget>
`);
document.body.appendChild(fragment);
```

**Только блочные хосты.** `<template shadowrootmode>` может быть только прямым дочерним элементом хоста — нельзя вкладывать его глубже внутри light DOM хоста.

## Итог

Declarative Shadow DOM закрывает главный пробел в экосистеме Web Components: теперь инкапсулированные компоненты можно полноценно рендерить на сервере. HTML с `<template shadowrootmode>` парсится браузером мгновенно — контент виден пользователю без JavaScript, а при гидратации компонент безопасно подключает логику через `this.shadowRoot`.

Ключевые моменты:
- `shadowrootmode="open"` — создаёт открытый Shadow Root при парсинге HTML
- `shadowrootmode="closed"` — Shadow Root недоступен через `element.shadowRoot`
- Слоты работают так же, как в императивном Shadow DOM
- В конструкторе Custom Element проверяйте `this.shadowRoot` перед вызовом `attachShadow()`
- `innerHTML` не активирует DSD — нужен нативный парсер или `Range.createContextualFragment()`

Для углублённого изучения JavaScript и работы с браузерными API смотрите курс на PurpleSchool: https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=declarative-shadow-dom