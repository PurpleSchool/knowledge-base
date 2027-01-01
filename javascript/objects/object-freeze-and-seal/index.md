---
metaTitle: "Object.freeze и Object.seal в JavaScript — полное руководство"
metaDescription: "Как использовать Object.freeze и Object.seal для защиты объектов от изменений в JavaScript. Отличия, примеры кода, глубокая заморозка."
author: "Антон Ларичев"
title: "Object.freeze и Object.seal в JavaScript"
preview: "Разбираем, чем отличаются Object.freeze и Object.seal, когда их применять и как реализовать глубокую заморозку объектов."
---

## Введение

В JavaScript объекты по умолчанию мутабельны: свойства можно добавлять, изменять и удалять в любой момент. Иногда такое поведение нежелательно — например, когда нужно защитить конфигурацию, константы или неизменяемые данные от случайных правок. Для этого язык предоставляет два встроенных метода: `Object.freeze` и `Object.seal`.

Оба метода ограничивают мутации объекта, но делают это по-разному. В этой статье разберём каждый из них, сравним поведение и рассмотрим практические сценарии применения.

## Object.freeze — полная заморозка

`Object.freeze` полностью запрещает любые изменения объекта:

- нельзя добавить новые свойства;
- нельзя удалить существующие свойства;
- нельзя изменить значения существующих свойств;
- нельзя изменить дескрипторы свойств (writable, configurable, enumerable);
- нельзя изменить прототип объекта.

```javascript
const config = {
  apiUrl: 'https://api.example.com',
  timeout: 5000,
  retries: 3,
};

Object.freeze(config);

config.apiUrl = 'https://other.com'; // молча игнорируется
config.newProp = 'value';            // молча игнорируется
delete config.timeout;               // молча игнорируется

console.log(config.apiUrl);  // 'https://api.example.com'
console.log(config.timeout); // 5000
```

В строгом режиме попытки изменить замороженный объект бросают `TypeError`:

```javascript
'use strict';

const point = Object.freeze({ x: 1, y: 2 });

point.x = 10; // TypeError: Cannot assign to read only property 'x'
```

### Проверка состояния объекта

Метод `Object.isFrozen` возвращает `true`, если объект заморожен:

```javascript
const obj = { a: 1 };

console.log(Object.isFrozen(obj)); // false

Object.freeze(obj);

console.log(Object.isFrozen(obj)); // true
```

Замороженный объект возвращается из `Object.freeze`, поэтому его можно замораживать прямо при объявлении:

```javascript
const STATUS = Object.freeze({
  PENDING: 'pending',
  ACTIVE: 'active',
  INACTIVE: 'inactive',
});
```

## Object.seal — частичная блокировка

`Object.seal` запрещает добавление и удаление свойств, но **позволяет изменять значения** уже существующих:

- нельзя добавить новые свойства;
- нельзя удалить существующие свойства;
- **можно изменять значения** существующих свойств;
- все свойства становятся non-configurable.

```javascript
const user = {
  name: 'Alice',
  age: 30,
};

Object.seal(user);

user.name = 'Bob';      // OK — изменение значения разрешено
user.email = 'a@b.com'; // игнорируется — новые свойства запрещены
delete user.age;         // игнорируется — удаление запрещено

console.log(user.name);  // 'Bob'
console.log(user.email); // undefined
console.log(user.age);   // 30
```

Аналогично `freeze`, в строгом режиме запрещённые операции бросают `TypeError`:

```javascript
'use strict';

const session = Object.seal({ id: 'abc', active: true });

session.newField = 'x'; // TypeError: Cannot add property newField, object is not extensible
delete session.id;       // TypeError: Cannot delete property 'id'
```

### Проверка состояния объекта

```javascript
const obj = { a: 1 };

console.log(Object.isSealed(obj)); // false

Object.seal(obj);

console.log(Object.isSealed(obj)); // true
```

Стоит отметить, что замороженный объект всегда является и запечатанным:

```javascript
const obj = Object.freeze({ a: 1 });

console.log(Object.isFrozen(obj)); // true
console.log(Object.isSealed(obj)); // true — freeze включает seal
```

## Сравнение freeze и seal

| Операция | Обычный объект | Object.seal | Object.freeze |
|---|---|---|---|
| Добавить свойство | да | нет | нет |
| Удалить свойство | да | нет | нет |
| Изменить значение | да | **да** | нет |
| Изменить дескриптор | да | нет | нет |

## Поверхностность операций

Оба метода работают **только на первом уровне** вложенности. Вложенные объекты остаются мутабельными:

```javascript
const settings = Object.freeze({
  server: {
    host: 'localhost',
    port: 3000,
  },
  debug: false,
});

settings.debug = true;           // игнорируется
settings.server.port = 9000;     // OK — вложенный объект не заморожен!

console.log(settings.debug);        // false
console.log(settings.server.port);  // 9000
```

То же самое справедливо для `Object.seal`:

```javascript
const data = Object.seal({
  meta: { version: 1 },
});

data.meta.version = 2;    // OK
data.meta.extra = 'test'; // OK — вложенный объект не запечатан
```

## Глубокая заморозка

Чтобы рекурсивно заморозить весь граф объекта, нужно реализовать `deepFreeze` вручную:

```javascript
function deepFreeze(obj) {
  if (obj === null || typeof obj !== 'object') {
    return obj;
  }

  Object.keys(obj).forEach((key) => {
    deepFreeze(obj[key]);
  });

  return Object.freeze(obj);
}

const config = deepFreeze({
  server: {
    host: 'localhost',
    port: 3000,
    tls: {
      enabled: true,
      cert: '/etc/ssl/cert.pem',
    },
  },
  debug: false,
});

config.server.port = 9000;          // игнорируется
config.server.tls.enabled = false;  // игнорируется

console.log(config.server.port);         // 3000
console.log(config.server.tls.enabled);  // true
```

При работе с циклическими ссылками нужна дополнительная защита:

```javascript
function deepFreeze(obj, visited = new WeakSet()) {
  if (obj === null || typeof obj !== 'object') {
    return obj;
  }

  if (visited.has(obj)) {
    return obj;
  }

  visited.add(obj);

  Object.keys(obj).forEach((key) => {
    deepFreeze(obj[key], visited);
  });

  return Object.freeze(obj);
}
```

## Поведение с массивами

Методы работают и с массивами, поскольку массивы — это объекты:

```javascript
const numbers = Object.freeze([1, 2, 3]);

numbers.push(4);    // TypeError в strict mode, иначе игнорируется
numbers[0] = 10;   // игнорируется
numbers.length = 0; // игнорируется

console.log(numbers); // [1, 2, 3]
```

Запечатанный массив позволяет менять существующие элементы, но запрещает изменение длины:

```javascript
const arr = Object.seal([1, 2, 3]);

arr[0] = 100;  // OK
arr.push(4);   // TypeError — изменяет length

console.log(arr); // [100, 2, 3]
```

## Object.preventExtensions — более мягкая альтернатива

Есть ещё один метод из того же семейства: `Object.preventExtensions`. Он запрещает только добавление новых свойств, оставляя полную свободу для изменения и удаления существующих:

```javascript
const obj = { a: 1, b: 2 };
Object.preventExtensions(obj);

obj.a = 10;    // OK
delete obj.b;  // OK
obj.c = 3;     // игнорируется (TypeError в strict mode)

console.log(obj); // { a: 10 }
```

Иерархия ограничений от мягкого к жёсткому:

```
preventExtensions → seal → freeze
```

Каждый последующий метод включает ограничения предыдущего и добавляет новые.

## Практические сценарии применения

### Константы и перечисления

Замороженные объекты — удобная замена отдельным `const`-переменным для групп связанных констант:

```javascript
const Direction = Object.freeze({
  UP: 'UP',
  DOWN: 'DOWN',
  LEFT: 'LEFT',
  RIGHT: 'RIGHT',
});

function move(direction) {
  if (!Object.values(Direction).includes(direction)) {
    throw new Error(`Unknown direction: ${direction}`);
  }
  // ...
}

move(Direction.UP);    // OK
move('UP');            // OK
move('DIAGONAL');      // Error
```

### Иммутабельные модели данных

При работе с Redux или другими паттернами иммутабельного состояния заморозка помогает поймать случайные мутации в разработке:

```javascript
function createStore(initialState) {
  let state = Object.freeze({ ...initialState });

  return {
    getState() {
      return state;
    },
    dispatch(newState) {
      state = Object.freeze({ ...state, ...newState });
    },
  };
}

const store = createStore({ count: 0, user: null });

store.getState().count = 5; // молча игнорируется — состояние защищено
store.dispatch({ count: 1 }); // правильный способ обновления
```

### Конфигурация окружения

```javascript
const ENV = deepFreeze({
  production: process.env.NODE_ENV === 'production',
  api: {
    baseUrl: process.env.API_URL,
    key: process.env.API_KEY,
  },
});

export default ENV;
```

### Запечатанные объекты для фиксированной структуры

`Object.seal` подходит, когда структура объекта должна оставаться стабильной, но значения должны обновляться:

```javascript
function createTimer() {
  return Object.seal({
    elapsed: 0,
    running: false,
    laps: [],
  });
}

const timer = createTimer();
timer.elapsed = 100;   // OK
timer.running = true;  // OK
timer.name = 'race';   // игнорируется — такого поля нет в схеме
```

## Производительность

Движки JavaScript, такие как V8, оптимизируют объекты с фиксированной формой (hidden classes). Замороженные и запечатанные объекты сигнализируют движку, что форма объекта не изменится, что может улучшить производительность при интенсивном чтении.

Однако для объектов, которые часто обновляются, лучше использовать обычные объекты или специализированные структуры данных, чтобы избежать издержек на создание копий.

## Ограничения и подводные камни

### Тихие ошибки вне strict mode

Вне строгого режима нарушения ограничений молча игнорируются, что затрудняет отладку. Всегда добавляйте `'use strict'` или используйте ES-модули (они всегда в strict mode):

```javascript
// ES-модули всегда работают в strict mode
// Файл module.js
const obj = Object.freeze({ x: 1 });
obj.x = 2; // TypeError автоматически
```

### Freeze не делает значения иммутабельными

Заморозка защищает ссылки на свойства, но не содержимое объектов, на которые они указывают:

```javascript
const state = Object.freeze({
  items: ['a', 'b', 'c'],
});

state.items = [];          // игнорируется
state.items.push('d');     // OK — массив не заморожен!

console.log(state.items);  // ['a', 'b', 'c', 'd']
```

### Symbol-ключи

`Object.keys` не возвращает symbol-ключи, поэтому стандартная реализация `deepFreeze` их пропустит. Для полноты нужно включить `Object.getOwnPropertySymbols`:

```javascript
function deepFreeze(obj, visited = new WeakSet()) {
  if (obj === null || typeof obj !== 'object') return obj;
  if (visited.has(obj)) return obj;

  visited.add(obj);

  [
    ...Object.keys(obj),
    ...Object.getOwnPropertySymbols(obj),
  ].forEach((key) => deepFreeze(obj[key], visited));

  return Object.freeze(obj);
}
```

## Итог

`Object.freeze` и `Object.seal` — простые, но мощные инструменты защиты данных:

- `Object.freeze` — когда объект должен быть полностью неизменяемым (константы, конфигурация, перечисления).
- `Object.seal` — когда структура объекта фиксирована, но значения должны обновляться.
- `Object.preventExtensions` — когда нужно только запретить добавление новых свойств.
- Оба метода поверхностны: для глубокой защиты реализуйте `deepFreeze` рекурсивно.
- В строгом режиме нарушения бросают `TypeError`, вне его — молча игнорируются.

Понимание этих методов помогает писать более предсказуемый код и защищает от трудноуловимых багов, связанных с непреднамеренными мутациями.

Чтобы углублённо изучить объекты, прототипы и все встроенные методы работы с данными в JavaScript, приходите на курс [JavaScript от основ до продвинутого уровня](https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=object-freeze-seal) на PurpleSchool.