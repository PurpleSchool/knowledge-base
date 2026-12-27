---
metaTitle: "Всплытие и перехват событий в JavaScript"
metaDescription: "Как работает распространение событий в DOM: фазы всплытия и перехвата, stopPropagation, делегирование событий с примерами."
author: "Антон Ларичев"
title: "Всплытие и перехват событий в JavaScript"
preview: "Разбираем механизм распространения событий в DOM: всплытие, перехват, делегирование и управление потоком событий."
---

## Как события распространяются в DOM

Когда пользователь кликает по элементу на странице, браузер не просто фиксирует клик на этом конкретном элементе. Событие проходит через дерево DOM по определённому маршруту. Этот механизм называется распространением событий (event propagation), и он состоит из трёх фаз.

Представьте такую структуру:

```html
<div id="outer">
  <div id="middle">
    <button id="inner">Нажми меня</button>
  </div>
</div>
```

Когда пользователь кликает по кнопке `#inner`, событие проходит следующий путь:

1. **Фаза перехвата (capturing)** — событие спускается от `document` вниз к целевому элементу: `document → html → body → #outer → #middle → #inner`
2. **Целевая фаза (target)** — событие достигает элемента, по которому кликнули
3. **Фаза всплытия (bubbling)** — событие поднимается обратно вверх: `#inner → #middle → #outer → body → html → document`

## Всплытие событий

Всплытие — это поведение по умолчанию. Когда событие происходит на элементе, оно сначала обрабатывается на нём, а затем на каждом родительском элементе вплоть до `document`.

```javascript
const outer = document.getElementById('outer');
const middle = document.getElementById('middle');
const inner = document.getElementById('inner');

outer.addEventListener('click', () => {
  console.log('outer');
});

middle.addEventListener('click', () => {
  console.log('middle');
});

inner.addEventListener('click', () => {
  console.log('inner');
});
```

При клике по кнопке в консоли появится:

```
inner
middle
outer
```

Событие «всплывает» снизу вверх. Это работает для большинства событий: `click`, `mousedown`, `mouseup`, `keydown`, `keyup`, `input`, `change` и других.

Некоторые события не всплывают. Например, `focus`, `blur`, `load`, `unload`, `scroll` (на конкретном элементе) не имеют фазы всплытия. Для `focus` и `blur` существуют аналоги `focusin` и `focusout`, которые всплывают.

## Перехват событий

Фаза перехвата работает в обратном направлении — от корня дерева к целевому элементу. По умолчанию обработчики, добавленные через `addEventListener`, срабатывают на фазе всплытия. Чтобы обработчик сработал на фазе перехвата, нужно передать `true` или `{ capture: true }` третьим аргументом.

```javascript
outer.addEventListener('click', () => {
  console.log('outer — перехват');
}, true);

middle.addEventListener('click', () => {
  console.log('middle — перехват');
}, true);

inner.addEventListener('click', () => {
  console.log('inner — перехват');
}, true);

outer.addEventListener('click', () => {
  console.log('outer — всплытие');
});

middle.addEventListener('click', () => {
  console.log('middle — всплытие');
});

inner.addEventListener('click', () => {
  console.log('inner — всплытие');
});
```

При клике по `#inner` вывод будет:

```
outer — перехват
middle — перехват
inner — перехват
inner — всплытие
middle — всплытие
outer — всплытие
```

Сначала проходят все обработчики фазы перехвата сверху вниз, затем на целевом элементе срабатывают оба обработчика (порядок определяется порядком регистрации), а потом событие всплывает обратно.

## Свойства объекта события

Объект события содержит несколько важных свойств для работы с распространением.

### event.target и event.currentTarget

```javascript
document.addEventListener('click', (event) => {
  console.log('target:', event.target);         // элемент, по которому кликнули
  console.log('currentTarget:', event.currentTarget); // элемент с обработчиком
});
```

`event.target` — это элемент, инициировавший событие. `event.currentTarget` — это элемент, на котором сейчас выполняется обработчик. Они различаются именно из-за механизма всплытия.

### event.eventPhase

Показывает текущую фазу распространения:

```javascript
document.addEventListener('click', (event) => {
  // 1 — CAPTURING_PHASE
  // 2 — AT_TARGET
  // 3 — BUBBLING_PHASE
  console.log(event.eventPhase);
}, true);
```

## Остановка распространения

### stopPropagation()

Метод `stopPropagation()` останавливает дальнейшее распространение события — оно не пойдёт ни вверх (при всплытии), ни вниз (при перехвате).

```javascript
middle.addEventListener('click', (event) => {
  event.stopPropagation();
  console.log('middle — всплытие остановлено');
});

outer.addEventListener('click', () => {
  console.log('outer — этот обработчик не выполнится');
});
```

Важно понимать: `stopPropagation()` останавливает распространение, но не отменяет другие обработчики на том же элементе.

```javascript
inner.addEventListener('click', (event) => {
  event.stopPropagation();
  console.log('первый обработчик на inner');
});

inner.addEventListener('click', () => {
  console.log('второй обработчик на inner — всё равно выполнится');
});
```

### stopImmediatePropagation()

Если нужно остановить и распространение, и все остальные обработчики на текущем элементе, используйте `stopImmediatePropagation()`.

```javascript
inner.addEventListener('click', (event) => {
  event.stopImmediatePropagation();
  console.log('первый обработчик — останавливает всё');
});

inner.addEventListener('click', () => {
  console.log('второй обработчик — не выполнится');
});

outer.addEventListener('click', () => {
  console.log('outer — не выполнится');
});
```

## Делегирование событий

Практическое применение всплытия — делегирование событий (event delegation). Вместо того чтобы вешать обработчик на каждый дочерний элемент, обработчик добавляется на родителя, а внутри него проверяется `event.target`.

### Пример без делегирования

```javascript
const items = document.querySelectorAll('.list-item');

// Неэффективно: N обработчиков для N элементов
items.forEach((item) => {
  item.addEventListener('click', (event) => {
    console.log('Клик по:', event.currentTarget.textContent);
  });
});
```

### Пример с делегированием

```javascript
const list = document.getElementById('list');

// Один обработчик на родителе
list.addEventListener('click', (event) => {
  const item = event.target.closest('.list-item');
  if (!item) return;

  console.log('Клик по:', item.textContent);
});
```

Метод `closest()` ищет ближайшего предка (или сам элемент), соответствующего селектору. Это важно, если внутри элемента списка есть вложенные теги — `event.target` может указывать на них.

### Делегирование для динамически добавляемых элементов

Главное преимущество делегирования — оно автоматически работает для элементов, добавленных в DOM позже.

```javascript
const todoList = document.getElementById('todo-list');

todoList.addEventListener('click', (event) => {
  if (event.target.matches('.delete-btn')) {
    const todoItem = event.target.closest('.todo-item');
    todoItem.remove();
  }

  if (event.target.matches('.complete-btn')) {
    const todoItem = event.target.closest('.todo-item');
    todoItem.classList.toggle('completed');
  }
});

// Этот элемент создан позже, но обработчик уже работает
function addTodo(text) {
  const item = document.createElement('li');
  item.className = 'todo-item';
  item.innerHTML = `
    <span>${text}</span>
    <button class="complete-btn">Готово</button>
    <button class="delete-btn">Удалить</button>
  `;
  todoList.appendChild(item);
}
```

## Реальный пример: аккордеон с делегированием

```html
<div class="accordion">
  <div class="accordion-item">
    <button class="accordion-header" data-index="0">Раздел 1</button>
    <div class="accordion-body">Содержимое раздела 1</div>
  </div>
  <div class="accordion-item">
    <button class="accordion-header" data-index="1">Раздел 2</button>
    <div class="accordion-body">Содержимое раздела 2</div>
  </div>
  <div class="accordion-item">
    <button class="accordion-header" data-index="2">Раздел 3</button>
    <div class="accordion-body">Содержимое раздела 3</div>
  </div>
</div>
```

```javascript
const accordion = document.querySelector('.accordion');

accordion.addEventListener('click', (event) => {
  const header = event.target.closest('.accordion-header');
  if (!header) return;

  const item = header.closest('.accordion-item');
  const body = item.querySelector('.accordion-body');
  const isOpen = item.classList.contains('open');

  // Закрываем все открытые секции
  accordion.querySelectorAll('.accordion-item.open').forEach((openItem) => {
    openItem.classList.remove('open');
    openItem.querySelector('.accordion-body').style.display = 'none';
  });

  // Открываем кликнутую, если она была закрыта
  if (!isOpen) {
    item.classList.add('open');
    body.style.display = 'block';
  }
});
```

Один обработчик управляет всем аккордеоном независимо от количества секций.

## Предотвращение действия по умолчанию

`preventDefault()` не связан напрямую с распространением события, но часто используется вместе с `stopPropagation()`. Он отменяет стандартное поведение браузера, но не влияет на распространение события.

```javascript
const link = document.querySelector('a');

link.addEventListener('click', (event) => {
  event.preventDefault(); // ссылка не откроется
  event.stopPropagation(); // событие не всплывёт
  console.log('Клик перехвачен');
});
```

Отличие от `stopPropagation()`: `preventDefault()` говорит браузеру «не делай то, что ты обычно делаешь при этом событии», а `stopPropagation()` говорит «не передавай событие другим элементам».

## Практические советы

**Используйте делегирование для списков и таблиц.** Если у вас таблица с сотнями строк и кнопками в каждой строке — повесьте один обработчик на `<tbody>`, а не тысячу на каждую ячейку.

**Будьте осторожны со stopPropagation().** Остановка всплытия может сломать сторонние библиотеки или компоненты, которые слушают события на `document`. Вместо этого проверяйте `event.target` внутри обработчика.

```javascript
// Лучше так:
document.addEventListener('click', (event) => {
  if (!event.target.closest('#modal')) {
    closeModal();
  }
});

// Чем так:
modal.addEventListener('click', (event) => {
  event.stopPropagation(); // ломает другие обработчики на document
});
```

**Используйте `closest()` вместо прямой проверки `event.target`.** Если структура вложенности изменится, обработчик останется рабочим.

```javascript
// Хрупко:
if (event.target.className === 'btn') { ... }

// Надёжно:
if (event.target.closest('.btn')) { ... }
```

**Удаляйте обработчики при необходимости.** При использовании делегирования не забывайте, что один обработчик работает для всех дочерних элементов. Если нужно временно отключить реакцию на конкретный элемент — добавьте атрибут или класс-флаг и проверяйте его.

```javascript
list.addEventListener('click', (event) => {
  const item = event.target.closest('.list-item');
  if (!item || item.dataset.disabled === 'true') return;

  handleItemClick(item);
});
```

## Итог

Механизм распространения событий в DOM работает в три фазы: перехват (сверху вниз), целевая фаза, всплытие (снизу вверх). По умолчанию обработчики срабатывают на фазе всплытия. Чтобы подключиться к фазе перехвата, передайте `{ capture: true }` в `addEventListener`.

Всплытие лежит в основе паттерна делегирования событий — мощного инструмента для работы с динамическими списками и большим количеством однотипных элементов. Вместо тысячи обработчиков — один на родителе.

Ключевые методы управления потоком:
- `stopPropagation()` — останавливает распространение, но не другие обработчики на том же элементе
- `stopImmediatePropagation()` — останавливает всё
- `preventDefault()` — отменяет действие браузера по умолчанию, не влияет на распространение

Для углублённого изучения JavaScript и работы с DOM записывайтесь на курс [JavaScript на PurpleSchool](https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=event-bubbling-and-capturing).