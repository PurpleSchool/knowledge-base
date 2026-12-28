---
metaTitle: "JavaScript утечки памяти: причины и устранение"
metaDescription: "Разбираем причины утечек памяти в JavaScript: замыкания, таймеры, DOM-узлы, обработчики событий. Как найти и устранить утечки с помощью DevTools."
author: "Антон Ларичев"
title: "JavaScript: утечки памяти"
preview: "Разбираем типичные причины утечек памяти в JavaScript и способы их обнаружения с помощью Chrome DevTools."
---

## Что такое утечка памяти

Утечка памяти (memory leak) — это ситуация, когда программа выделяет память для объектов, которые больше не нужны, но не освобождает её. В JavaScript управление памятью автоматическое: за это отвечает сборщик мусора (garbage collector, GC). Однако даже при наличии GC утечки возможны — если на объект сохраняется хотя бы одна ссылка, он не будет удалён.

Утечки памяти в браузерных приложениях приводят к:
- постепенному увеличению потребления оперативной памяти;
- замедлению работы приложения;
- зависаниям и крашам вкладки браузера.

## Как работает сборщик мусора

JavaScript использует алгоритм **mark-and-sweep** (пометить и удалить). Сборщик мусора периодически проходит по всем объектам, начиная с «корневых» (глобальный объект `window`, стек вызовов). Объекты, до которых можно добраться из корня, считаются «живыми» и остаются в памяти. Всё остальное помечается и удаляется.

```javascript
let obj = { name: "Alice" };
// obj — живой объект, на него есть ссылка из переменной

obj = null;
// теперь объект недостижим из корня, GC его удалит
```

Утечка возникает, когда объект формально больше не нужен, но ссылка на него всё ещё существует где-то в коде — в замыкании, глобальной переменной, обработчике события и т.д.

## Основные причины утечек памяти

### Глобальные переменные

Самый простой случай — случайное создание глобальной переменной. В нестрогом режиме (`non-strict mode`) переменная, объявленная без `let`, `const` или `var`, автоматически становится свойством объекта `window`.

```javascript
function processData() {
  // ошибка: пропущено let/const/var
  result = { largeArray: new Array(1000000).fill("data") };
}

processData();
// result теперь window.result и никогда не будет удалён
```

Используйте `'use strict'` или современный синтаксис модулей — они делают такое поведение невозможным:

```javascript
"use strict";

function processData() {
  // ReferenceError: result is not defined
  result = { largeArray: new Array(1000000).fill("data") };
}
```

### Забытые таймеры и интервалы

`setInterval` удерживает ссылку на свой колбэк и все замкнутые в нём переменные до тех пор, пока интервал не будет явно отменён через `clearInterval`.

```javascript
function startPolling() {
  const cache = new Map();

  // интервал держит ссылку на cache вечно
  setInterval(() => {
    cache.set(Date.now(), fetchData());
    console.log("Polling...", cache.size);
  }, 1000);

  // если не вызвать clearInterval, cache будет расти бесконечно
}

startPolling();
```

Правильный подход — всегда хранить идентификатор таймера и очищать его при завершении работы:

```javascript
class PollingService {
  constructor() {
    this.cache = new Map();
    this.intervalId = null;
  }

  start() {
    this.intervalId = setInterval(() => {
      this.cache.set(Date.now(), this.fetchData());
    }, 1000);
  }

  stop() {
    if (this.intervalId !== null) {
      clearInterval(this.intervalId);
      this.intervalId = null;
      this.cache.clear();
    }
  }

  fetchData() {
    return Math.random();
  }
}

const service = new PollingService();
service.start();

// позже, когда сервис больше не нужен
service.stop();
```

### Замыкания

Замыкания — мощный инструмент JavaScript, но они могут непреднамеренно удерживать в памяти объекты, которые уже не нужны.

```javascript
function createHandler() {
  const largeData = new Array(1000000).fill("heavy data");

  return function handler() {
    // largeData используется только при первом вызове
    if (!handler.used) {
      processOnce(largeData[0]);
      handler.used = true;
    }
    // но largeData остаётся в замыкании навсегда
  };
}

const fn = createHandler();
// largeData будет жить в памяти, пока жива переменная fn
```

Решение — явно обнулять ссылки после использования:

```javascript
function createHandler() {
  let largeData = new Array(1000000).fill("heavy data");

  return function handler() {
    if (largeData) {
      processOnce(largeData[0]);
      largeData = null; // освобождаем ссылку после использования
    }
  };
}
```

### Слушатели событий

Слушатели событий (event listeners) — одна из самых распространённых причин утечек в браузерных приложениях. Если добавить обработчик к DOM-элементу, а затем удалить сам элемент из DOM без удаления обработчика, то колбэк и всё, что он замыкает, останется в памяти.

```javascript
class Modal {
  constructor() {
    this.data = new Array(100000).fill("modal data");
  }

  show() {
    const button = document.getElementById("close-btn");

    // каждый вызов show() добавляет новый обработчик поверх старого
    button.addEventListener("click", () => {
      this.hide();
    });
  }

  hide() {
    document.getElementById("modal").style.display = "none";
  }
}

const modal = new Modal();
modal.show(); // 1 обработчик
modal.show(); // 2 обработчика
modal.show(); // 3 обработчика...
```

Если обработчик нужен только один раз, используйте флаг `{ once: true }` — он удалит обработчик автоматически после первого срабатывания:

```javascript
class Modal {
  constructor() {
    this.data = new Array(100000).fill("modal data");
  }

  show() {
    const button = document.getElementById("close-btn");
    button.addEventListener("click", () => this.hide(), { once: true });
    document.getElementById("modal").style.display = "flex";
  }

  hide() {
    document.getElementById("modal").style.display = "none";
  }
}
```

Для многократного переиспользования храните ссылку на обработчик и удаляйте его явно:

```javascript
class Modal {
  constructor() {
    this.data = new Array(100000).fill("modal data");
    this.button = document.getElementById("close-btn");
    // bind создаёт стабильную ссылку, которую можно передать в removeEventListener
    this.handleClose = this.hide.bind(this);
  }

  show() {
    this.button.removeEventListener("click", this.handleClose);
    this.button.addEventListener("click", this.handleClose);
    document.getElementById("modal").style.display = "flex";
  }

  hide() {
    document.getElementById("modal").style.display = "none";
  }

  destroy() {
    this.button.removeEventListener("click", this.handleClose);
  }
}
```

### Отсоединённые DOM-узлы

Если удалить элемент из DOM, но сохранить на него ссылку в JavaScript-переменной, элемент останется в памяти — это называется detached DOM node.

```javascript
function buildList() {
  const list = document.getElementById("list");
  const refs = [];

  for (let i = 0; i < 100; i++) {
    const item = document.createElement("li");
    item.textContent = `Item ${i}`;
    list.appendChild(item);
    refs.push(item); // сохраняем ссылки
  }

  list.innerHTML = ""; // удаляем из DOM...
  return refs;         // ...но возвращаем 100 ссылок на удалённые узлы
}

const detached = buildList();
// 100 DOM-узлов «висят» в памяти, пока жива переменная detached
```

Решение — не хранить ссылки на DOM-элементы дольше, чем нужно. Если нужны данные, извлекайте их сразу:

```javascript
function buildList() {
  const list = document.getElementById("list");

  for (let i = 0; i < 100; i++) {
    const item = document.createElement("li");
    item.textContent = `Item ${i}`;
    list.appendChild(item);
    // ссылку не сохраняем
  }

  // читаем нужные данные до очистки
  const texts = Array.from(list.children).map(el => el.textContent);
  list.innerHTML = "";

  return texts; // возвращаем только данные, не DOM-узлы
}
```

### Использование WeakMap вместо Map

Для хранения метаданных, связанных с DOM-элементами или объектами, используйте `WeakMap`. В отличие от `Map`, он держит «слабые» ссылки: если ключ (объект) стал недостижим из корня, запись автоматически исчезает из `WeakMap`.

```javascript
// ПЛОХО: Map удерживает элементы в памяти даже после удаления из DOM
const meta = new Map();

function attach(element, data) {
  meta.set(element, data);
}
// element удалён из DOM, но Map всё ещё хранит ссылку на него


// ХОРОШО: WeakMap не мешает сборщику мусора
const meta = new WeakMap();

function attach(element, data) {
  meta.set(element, data);
}
// при удалении element из DOM запись из WeakMap исчезнет автоматически
```

## Как обнаружить утечки памяти

### Chrome DevTools: вкладка Memory

Вкладка **Memory** в Chrome DevTools — основной инструмент диагностики.

1. Откройте DevTools (F12) и перейдите на вкладку **Memory**.
2. Выберите тип профилирования **Heap snapshot**.
3. Сделайте снимок до выполнения подозрительного кода.
4. Выполните сценарий, который может вызвать утечку.
5. Сделайте ещё один снимок.
6. Переключитесь в режим **Comparison** и отфильтруйте по **Objects allocated between snapshots**.

Если после «очистки» объекты всё ещё присутствуют в снимке — утечка подтверждена.

### Chrome DevTools: вкладка Performance

Вкладка **Performance** позволяет наблюдать за памятью в реальном времени.

1. Нажмите **Record** и установите флажок **Memory**.
2. Выполните несколько итераций подозрительного сценария.
3. Остановите запись.

Если линия памяти на графике постоянно растёт и не падает после срабатывания GC — утечка есть.

### Программная проверка

Для быстрой диагностики в Chrome можно использовать `performance.memory`:

```javascript
function checkMemory(label) {
  if (performance.memory) {
    const mb = (bytes) => (bytes / 1024 / 1024).toFixed(2);
    console.log(`[${label}] Used: ${mb(performance.memory.usedJSHeapSize)} MB`);
  }
}

checkMemory("before");
runSuspiciousCode();
checkMemory("after");
```

## Практические рекомендации

### AbortController для отмены запросов

`AbortController` позволяет отменять `fetch`-запросы при уничтожении компонента и предотвращать обновление состояния после размонтирования:

```javascript
class DataLoader {
  constructor() {
    this.controller = new AbortController();
  }

  async load(url) {
    try {
      const response = await fetch(url, {
        signal: this.controller.signal,
      });
      return response.json();
    } catch (err) {
      if (err.name === "AbortError") {
        console.log("Request cancelled");
      }
    }
  }

  destroy() {
    this.controller.abort();
  }
}

const loader = new DataLoader();
loader.load("/api/data");

// при удалении компонента
loader.destroy();
```

### Ограничение размера кешей

Неограниченный кеш — медленная утечка. Простой LRU-кеш решает проблему:

```javascript
class LRUCache {
  constructor(maxSize) {
    this.maxSize = maxSize;
    this.cache = new Map();
  }

  get(key) {
    if (!this.cache.has(key)) return null;
    const value = this.cache.get(key);
    this.cache.delete(key);
    this.cache.set(key, value);
    return value;
  }

  set(key, value) {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    } else if (this.cache.size >= this.maxSize) {
      // удаляем наиболее давно использованный элемент
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(key, value);
  }
}

const cache = new LRUCache(100);
cache.set("user:1", { name: "Alice" });
```

## Итоги

Утечки памяти в JavaScript возникают, когда GC не может удалить объект из-за случайно сохранённой ссылки. Основные источники проблем:

- глобальные переменные, созданные без объявления;
- незакрытые интервалы и таймеры;
- замыкания, удерживающие ненужные данные;
- слушатели событий без последующего `removeEventListener`;
- ссылки на отсоединённые DOM-узлы.

Для диагностики используйте вкладку **Memory** в Chrome DevTools. Для профилактики применяйте `WeakMap`/`WeakSet`, `AbortController`, явную очистку при уничтожении компонентов и кеши с ограниченным размером.

Чтобы глубже разобраться с работой браузера, DOM и оптимизацией JavaScript-приложений, записывайтесь на курс [JavaScript для профессионалов](https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=memory-leaks) на PurpleSchool.