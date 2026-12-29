---
metaTitle: "IIFE в JavaScript — что это и как использовать"
metaDescription: "IIFE (Immediately Invoked Function Expression) в JavaScript — синтаксис, области видимости, паттерны применения с практическими примерами."
author: "Антон Ларичев"
title: "IIFE (Немедленно вызываемые функции) в JavaScript"
preview: "IIFE — функция, которая объявляется и немедленно вызывается. Разбираем синтаксис, зачем нужны и где применяются в реальных проектах."
---

## Что такое IIFE

IIFE (Immediately Invoked Function Expression — немедленно вызываемое функциональное выражение) — это паттерн в JavaScript, при котором функция определяется и тут же вызывается, не присваиваясь никакой переменной.

```javascript
(function () {
  console.log('Эта функция выполнилась немедленно');
})();
```

В результате выполнения этого кода в консоль сразу выведется строка, и функция больше нигде не будет доступна — она анонимна и не имеет ссылки во внешней области видимости.

## Синтаксис IIFE

Существует несколько равнозначных способов записи IIFE.

**Классический вариант (скобки снаружи):**

```javascript
(function () {
  // тело функции
}());
```

**Альтернативный вариант (скобки вызова снаружи обёртки):**

```javascript
(function () {
  // тело функции
})();
```

Оба варианта семантически идентичны. Первый предпочитал Дуглас Крокфорд, второй встречается чаще в современном коде — выбор остаётся за командой.

**IIFE со стрелочной функцией:**

```javascript
(() => {
  console.log('Стрелочная IIFE');
})();
```

**IIFE с возвращаемым значением:**

```javascript
const result = (function () {
  const x = 10;
  const y = 20;
  return x + y;
})();

console.log(result); // 30
```

**IIFE с параметрами:**

```javascript
(function (name, age) {
  console.log(`Имя: ${name}, возраст: ${age}`);
})('Алексей', 25);
```

## Зачем нужен этот паттерн

### Изоляция области видимости

До появления `let` и `const` в ES6 единственным способом создать локальную область видимости в JavaScript были функции. IIFE позволяла «спрятать» переменные от глобальной области видимости.

```javascript
// Без IIFE — переменная попадает в глобальную область
var counter = 0;

// С IIFE — переменная изолирована
(function () {
  var counter = 0; // не загрязняет глобальный scope
  counter++;
  console.log(counter); // 1
})();

console.log(typeof counter); // 'undefined'
```

Это было критически важно при написании библиотек и скриптов, которые подключались на страницу рядом с другим кодом — конфликты имён переменных были реальной проблемой.

### Предотвращение конфликтов имён

Представьте, что два скрипта на странице объявляют переменную `utils`. IIFE решала эту проблему:

```javascript
// script-a.js
(function () {
  var utils = {
    format: function (str) {
      return str.trim().toLowerCase();
    },
  };

  // utils доступна только внутри этой IIFE
  console.log(utils.format(' Hello World '));
})();

// script-b.js — своя независимая utils
(function () {
  var utils = {
    format: function (num) {
      return num.toFixed(2);
    },
  };

  console.log(utils.format(3.14159));
})();
```

## Паттерн модуля на основе IIFE

IIFE стала основой паттерна «Модуль» — одного из ключевых паттернов проектирования в JavaScript до появления ES-модулей.

```javascript
const userModule = (function () {
  // Приватное состояние — недоступно снаружи
  let _users = [];
  let _nextId = 1;

  // Приватная функция
  function _validate(name) {
    return typeof name === 'string' && name.length > 0;
  }

  // Публичный интерфейс
  return {
    add(name) {
      if (!_validate(name)) {
        throw new Error('Некорректное имя пользователя');
      }
      const user = { id: _nextId++, name };
      _users.push(user);
      return user;
    },

    getAll() {
      return [..._users];
    },

    count() {
      return _users.length;
    },
  };
})();

userModule.add('Иван');
userModule.add('Мария');
console.log(userModule.count()); // 2
console.log(userModule.getAll()); // [{ id: 1, name: 'Иван' }, { id: 2, name: 'Мария' }]

// Приватные данные недоступны напрямую
console.log(userModule._users); // undefined
```

Этот паттерн реализует инкапсуляцию: снаружи видно только то, что явно возвращено из IIFE.

## Пример с замыканием внутри IIFE

IIFE часто использовалась для корректной работы замыканий в циклах — классическая ловушка с `var`:

```javascript
// Проблема: все обработчики выводят одно и то же значение
for (var i = 0; i < 3; i++) {
  setTimeout(function () {
    console.log(i); // всегда 3, 3, 3
  }, 100);
}

// Решение через IIFE — фиксируем значение i в каждой итерации
for (var i = 0; i < 3; i++) {
  (function (index) {
    setTimeout(function () {
      console.log(index); // 0, 1, 2 — корректно
    }, 100);
  })(i);
}
```

Сегодня эту проблему решает `let`, создающий отдельный binding для каждой итерации:

```javascript
// Современное решение
for (let i = 0; i < 3; i++) {
  setTimeout(function () {
    console.log(i); // 0, 1, 2
  }, 100);
}
```

## IIFE и глобальный объект

Один из распространённых паттернов — передача глобального объекта в IIFE как аргумента, чтобы минимизировать зависимость от глобального контекста и упростить минификацию:

```javascript
(function (global, $) {
  // Внутри используем local aliases
  // Минификатор может сжать 'global' и '$' до однобуквенных имён
  global.myLibrary = {
    version: '1.0.0',
    init() {
      $('body').addClass('initialized');
    },
  };
})(window, jQuery);
```

## Асинхронная IIFE

С появлением `async/await` IIFE получила новое применение — запуск асинхронного кода на верхнем уровне в окружениях, где top-level `await` не поддерживается:

```javascript
// Без поддержки top-level await
(async function () {
  try {
    const response = await fetch('https://api.example.com/users');
    const users = await response.json();
    console.log('Пользователи:', users);
  } catch (error) {
    console.error('Ошибка загрузки:', error);
  }
})();

// Стрелочная версия
(async () => {
  const data = await loadData();
  renderApp(data);
})();
```

В современных Node.js-проектах и браузерах с поддержкой ES2022 можно использовать top-level `await` напрямую, но async IIFE остаётся актуальной для CommonJS-модулей.

## Когда IIFE актуальна сегодня

С появлением ES-модулей (`import`/`export`) и блочной области видимости через `let`/`const` IIFE утратила роль основного инструмента изоляции. Тем не менее паттерн остаётся полезным в ряде сценариев.

**Инициализационный код, который нужно выполнить один раз:**

```javascript
const config = (() => {
  const env = process.env.NODE_ENV;
  const isDev = env === 'development';

  return {
    apiUrl: isDev ? 'http://localhost:3000' : 'https://api.production.com',
    debug: isDev,
    timeout: isDev ? 10000 : 5000,
  };
})();

console.log(config.apiUrl);
```

**Создание замкнутых счётчиков и фабрик:**

```javascript
const createCounter = (start = 0) => {
  return (() => {
    let count = start;
    return {
      increment: () => ++count,
      decrement: () => --count,
      value: () => count,
      reset: () => {
        count = start;
      },
    };
  })();
};

const counter = createCounter(10);
console.log(counter.value());     // 10
console.log(counter.increment()); // 11
console.log(counter.increment()); // 12
console.log(counter.decrement()); // 11
counter.reset();
console.log(counter.value());     // 10
```

**Работа с легаси-кодом без поддержки модулей:**

В проектах, где скрипты подключаются напрямую через `<script>` без сборщика, IIFE по-прежнему остаётся надёжным способом изоляции кода.

## Типичные ошибки

**Забытая точка с запятой перед IIFE.** Если предыдущая строка заканчивается без `;`, интерпретатор попытается вызвать результат этой строки как функцию:

```javascript
const a = 1

// Интерпретируется как: const a = 1(function(){...})()
// Ошибка: a is not a function
(function () {
  console.log('IIFE');
})();

// Защитный вариант — ведущая точка с запятой
;(function () {
  console.log('Безопасная IIFE');
})();
```

**Попытка получить имя функции снаружи:**

```javascript
(function namedIIFE() {
  // Имя namedIIFE доступно только внутри самой функции
  // Это полезно для рекурсии внутри IIFE
  console.log(typeof namedIIFE); // 'function'
})();

console.log(typeof namedIIFE); // 'undefined'
```

## IIFE vs ES-модули

| Критерий | IIFE | ES-модули |
|---|---|---|
| Изоляция | Через замыкание | Встроенная |
| Экспорт | Возвращаемое значение | `export` |
| Загрузка | Синхронная | Поддержка `async` |
| Поддержка браузеров | Везде | Современные браузеры / сборщики |
| Читаемость | Хуже | Лучше |

В новых проектах ES-модули предпочтительнее. IIFE остаётся инструментом для специфических случаев и работы с легаси-кодом.

## Итог

IIFE — фундаментальный паттерн JavaScript, который решал проблему отсутствия модульности в языке задолго до ES6. Понимание этого паттерна важно для:

- чтения и поддержки легаси-кода
- понимания того, как работают замыкания
- создания изолированных инициализационных блоков
- запуска async-кода там, где top-level await недоступен

Если вы хотите глубже разобраться с функциями, замыканиями и другими концепциями JavaScript — приходите на курс по JavaScript на PurpleSchool.

[Курс по JavaScript на PurpleSchool](https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=javascript-iife)