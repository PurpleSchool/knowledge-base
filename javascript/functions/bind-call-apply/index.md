---
metaTitle: "bind, call и apply в JavaScript — полное руководство"
metaDescription: "Как работают методы bind, call и apply в JavaScript: управление контекстом this, отличия методов, практические примеры применения."
author: "Антон Ларичев"
title: "Методы bind, call и apply в JavaScript"
preview: "Разбираем методы bind, call и apply — как они управляют контекстом this и в чём принципиальное отличие каждого из них."
---

## Зачем нужны bind, call и apply

В JavaScript каждая функция выполняется в определённом контексте — значении `this`. По умолчанию `this` определяется в момент вызова функции, а не в момент её объявления. Это приводит к ситуациям, когда одна и та же функция в разных местах получает разный контекст.

Методы `bind`, `call` и `apply` позволяют явно задать, каким будет `this` внутри функции. Это фундаментальный инструмент для работы с объектами, классами, обработчиками событий и заимствованием методов.

## Как работает this

Прежде чем разбирать методы, важно понять, почему `this` может «потеряться».

```javascript
const user = {
  name: 'Алексей',
  greet() {
    console.log(`Привет, я ${this.name}`);
  }
};

user.greet(); // Привет, я Алексей

const fn = user.greet;
fn(); // Привет, я undefined
```

Когда мы присваиваем метод объекта в переменную и вызываем её отдельно, `this` больше не указывает на `user`. В строгом режиме (`'use strict'`) `this` будет `undefined`, в нестрогом — глобальный объект (`window` в браузере).

Именно для решения таких ситуаций существуют `call`, `apply` и `bind`.

## Метод call

`call` вызывает функцию немедленно, передавая явный контекст в качестве первого аргумента. Остальные аргументы передаются по одному через запятую.

**Синтаксис:**

```javascript
func.call(thisArg, arg1, arg2, ...)
```

**Пример — явный вызов с контекстом:**

```javascript
function greet(greeting, punctuation) {
  console.log(`${greeting}, я ${this.name}${punctuation}`);
}

const user = { name: 'Мария' };

greet.call(user, 'Привет', '!'); // Привет, я Мария!
```

Функция `greet` не является методом объекта `user`, но благодаря `call` внутри неё `this` указывает на `user`.

**Пример — заимствование метода:**

```javascript
const admin = {
  name: 'Администратор',
  describe() {
    console.log(`Пользователь: ${this.name}, роль: ${this.role}`);
  }
};

const moderator = { name: 'Иван', role: 'moderator' };

admin.describe.call(moderator); // Пользователь: Иван, роль: moderator
```

Здесь мы используем метод `describe` объекта `admin`, но выполняем его в контексте объекта `moderator`.

**Пример — работа с псевдомассивом `arguments`:**

```javascript
function logArgs() {
  const args = Array.prototype.slice.call(arguments);
  console.log(args);
}

logArgs(1, 2, 3); // [1, 2, 3]
```

Объект `arguments` не является настоящим массивом, но метод `slice` из `Array.prototype` можно применить к нему через `call`.

## Метод apply

`apply` работает так же, как `call` — вызывает функцию немедленно с явным контекстом. Принципиальное отличие одно: аргументы передаются не по одному, а в виде массива.

**Синтаксис:**

```javascript
func.apply(thisArg, [argsArray])
```

**Пример — передача аргументов массивом:**

```javascript
function sum(a, b, c) {
  return a + b + c;
}

const numbers = [1, 2, 3];

console.log(sum.apply(null, numbers)); // 6
```

Здесь передаём `null` как `thisArg`, потому что функция `sum` не использует `this`.

**Пример — поиск максимума в массиве:**

```javascript
const scores = [45, 78, 23, 91, 56];

const max = Math.max.apply(null, scores);
console.log(max); // 91
```

`Math.max` принимает аргументы через запятую, но не принимает массив напрямую. `apply` позволяет «раскрыть» массив в список аргументов.

> Начиная с ES6, для той же цели удобнее использовать spread-оператор: `Math.max(...scores)`. Но `apply` остаётся актуальным в коде, где нужно явно управлять контекстом и одновременно передавать аргументы массивом.

**Пример — apply с контекстом:**

```javascript
function introduce(city, country) {
  console.log(`${this.name} из ${city}, ${country}`);
}

const person = { name: 'Елена' };
const location = ['Москва', 'Россия'];

introduce.apply(person, location); // Елена из Москва, Россия
```

## Метод bind

`bind` не вызывает функцию немедленно. Он создаёт и возвращает новую функцию с привязанным контекстом. Эту новую функцию можно сохранить в переменную и вызвать позже.

**Синтаксис:**

```javascript
const boundFunc = func.bind(thisArg, arg1, arg2, ...)
```

**Пример — сохранение контекста:**

```javascript
const counter = {
  count: 0,
  increment() {
    this.count++;
    console.log(this.count);
  }
};

const increment = counter.increment.bind(counter);

setTimeout(increment, 1000); // Через секунду выведет: 1
```

Без `bind` внутри `setTimeout` `this` указывал бы на глобальный объект, и `this.count` был бы `undefined`.

**Пример — обработчик событий:**

```javascript
class Button {
  constructor(label) {
    this.label = label;
    this.element = document.createElement('button');
    this.element.textContent = label;

    // Без bind — this внутри handleClick будет указывать на DOM-элемент
    this.element.addEventListener('click', this.handleClick.bind(this));
  }

  handleClick() {
    console.log(`Нажата кнопка: ${this.label}`);
  }
}

const btn = new Button('Отправить');
document.body.appendChild(btn.element);
```

Обработчик DOM-события по умолчанию получает `this` равным DOM-элементу. `bind(this)` фиксирует контекст экземпляра класса.

**Частичное применение (partial application):**

`bind` позволяет не только фиксировать `this`, но и заранее «подставить» часть аргументов.

```javascript
function multiply(factor, number) {
  return factor * number;
}

const double = multiply.bind(null, 2);
const triple = multiply.bind(null, 3);

console.log(double(5));  // 10
console.log(triple(5));  // 15
console.log(double(10)); // 20
```

Мы создали специализированные функции `double` и `triple` из общей функции `multiply`, зафиксировав первый аргумент. Это классический паттерн функционального программирования.

**Ещё один пример частичного применения:**

```javascript
function request(baseUrl, endpoint, params) {
  return fetch(`${baseUrl}${endpoint}`, { body: JSON.stringify(params) });
}

const apiRequest = request.bind(null, 'https://api.example.com');

apiRequest('/users', { page: 1 });
apiRequest('/products', { category: 'electronics' });
```

## Сравнение call, apply и bind

| Метод | Вызов | Аргументы | Возвращает |
|-------|-------|-----------|------------|
| `call` | Немедленный | Перечислением | Результат функции |
| `apply` | Немедленный | Массивом | Результат функции |
| `bind` | Отложенный | Перечислением (опционально) | Новую функцию |

Простое правило для запоминания:
- `call` — **c**omma-separated arguments (аргументы через запятую)
- `apply` — **a**rray of arguments (аргументы массивом)
- `bind` — возвращает **b**ound function (привязанную функцию)

## Практические паттерны

### Заимствование методов между объектами

```javascript
const arrayLike = { 0: 'a', 1: 'b', 2: 'c', length: 3 };

// Массив нам не принадлежит, но метод join можно заимствовать
const result = Array.prototype.join.call(arrayLike, '-');
console.log(result); // a-b-c

// Аналогично с forEach
Array.prototype.forEach.call(arrayLike, (item) => {
  console.log(item.toUpperCase());
});
// A
// B
// C
```

### Декоратор с сохранением контекста

```javascript
function memoize(fn) {
  const cache = new Map();

  return function(...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      return cache.get(key);
    }
    // Используем apply, чтобы сохранить контекст вызова
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const obj = {
  multiplier: 10,
  compute: memoize(function(n) {
    return n * this.multiplier;
  })
};

console.log(obj.compute(5));  // 50
console.log(obj.compute(5));  // 50 (из кэша)
```

### Связывание всех методов класса

```javascript
class EventEmitter {
  constructor() {
    this.listeners = [];

    // Привязываем методы один раз в конструкторе
    this.emit = this.emit.bind(this);
    this.on = this.on.bind(this);
  }

  on(event, callback) {
    this.listeners.push({ event, callback });
  }

  emit(event, data) {
    this.listeners
      .filter(l => l.event === event)
      .forEach(l => l.callback(data));
  }
}
```

## Частые ошибки

**Повторный вызов bind не переопределяет контекст:**

```javascript
function showName() {
  console.log(this.name);
}

const first = { name: 'Первый' };
const second = { name: 'Второй' };

const bound = showName.bind(first);
const rebound = bound.bind(second);

rebound(); // Первый — bind можно применить только один раз
```

Как только функция привязана через `bind`, её контекст нельзя изменить повторным вызовом `bind`, `call` или `apply`.

**Стрелочные функции игнорируют call, apply и bind:**

```javascript
const arrow = () => {
  console.log(this.name);
};

const obj = { name: 'Тест' };

arrow.call(obj);  // undefined — this стрелки определён лексически
arrow.apply(obj); // undefined
arrow.bind(obj)(); // undefined
```

Стрелочные функции не имеют собственного `this`. Они захватывают его из внешнего лексического контекста, и никакой способ изменить его через `bind`/`call`/`apply` не сработает.

**Лишний вызов bind в каждом рендере (React):**

```javascript
// Плохо — новая функция создаётся при каждом рендере
class Component extends React.Component {
  render() {
    return <button onClick={this.handleClick.bind(this)}>Клик</button>;
  }
}

// Лучше — bind один раз в конструкторе
class Component extends React.Component {
  constructor(props) {
    super(props);
    this.handleClick = this.handleClick.bind(this);
  }

  render() {
    return <button onClick={this.handleClick}>Клик</button>;
  }
}
```

## Итог

- `call` — немедленный вызов с явным `this`, аргументы передаются через запятую
- `apply` — немедленный вызов с явным `this`, аргументы передаются массивом
- `bind` — создаёт новую функцию с зафиксированным `this` и (опционально) частично применёнными аргументами

Эти методы не устарели с появлением стрелочных функций и классов — они по-прежнему необходимы для работы с унаследованным кодом, заимствования методов, создания декораторов и частичного применения функций.

Чтобы углубить знания о функциях, контексте и других механизмах JavaScript, смотрите курс [JavaScript на PurpleSchool](https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=js-bind-call-apply).