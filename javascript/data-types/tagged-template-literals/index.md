---
metaTitle: "Тегированные шаблонные строки JavaScript — полный гайд"
metaDescription: "Тегированные шаблонные строки в JavaScript: синтаксис, аргументы функции-тега, raw-строки и практические примеры — SQL, HTML-экранирование, i18n."
author: "Антон Ларичев"
title: "Тегированные шаблонные строки в JavaScript"
preview: "Разбираем тегированные шаблонные строки: как работают функции-теги, зачем нужен raw, и где это применяется на практике."
---

## Что такое тегированные шаблонные строки

Обычные шаблонные строки (template literals) позволяют встраивать выражения в строку через `${...}`. Тегированные шаблонные строки — это расширение этого механизма: перед обратными кавычками ставится функция-тег, которая получает контроль над сборкой итоговой строки.

```javascript
const result = tag`Hello, ${name}! You have ${count} messages.`;
```

Здесь `tag` — обычная функция JavaScript. Она вызывается автоматически, получает разобранный шаблон и возвращает любое значение (не обязательно строку).

Тегированные шаблоны — не синтаксический сахар. Это полноценный механизм, который лежит в основе таких инструментов как `styled-components`, `graphql-tag`, `sql-template-strings` и многих других.

## Сигнатура функции-тега

Когда JavaScript встречает тегированный шаблон, он разбирает строку на части и вызывает функцию-тег со следующими аргументами:

- `strings` — массив строковых фрагментов (тип `TemplateStringsArray`)
- `...values` — интерполированные значения через rest-параметр

```javascript
function tag(strings, ...values) {
  console.log(strings); // ['Hello, ', '! You have ', ' messages.']
  console.log(values);  // ['Alice', 5]
}

const name = 'Alice';
const count = 5;
tag`Hello, ${name}! You have ${count} messages.`;
```

Количество строковых фрагментов всегда равно `values.length + 1`. Если шаблон начинается или заканчивается интерполяцией, крайние фрагменты будут пустыми строками.

```javascript
function inspect(strings, ...values) {
  console.log(strings.length); // 3
  console.log(values.length);  // 2
}

inspect`${1}${2}`;    // strings: ['', '', ''], values: [1, 2]
inspect`a${1}b${2}c`; // strings: ['a', 'b', 'c'], values: [1, 2]
```

## Простейшая реализация тега

Понять механизм легче всего, написав тег, который воспроизводит поведение обычной шаблонной строки:

```javascript
function identity(strings, ...values) {
  return strings.reduce((result, str, i) => {
    return result + str + (values[i] !== undefined ? values[i] : '');
  }, '');
}

const a = 10;
const b = 20;
console.log(identity`Sum: ${a} + ${b} = ${a + b}`);
// 'Sum: 10 + 20 = 30'
```

## Свойство raw

Массив `strings` содержит дополнительное свойство `raw` — массив тех же фрагментов, но без обработки escape-последовательностей.

```javascript
function showRaw(strings) {
  console.log(strings[0]);     // обработанная строка (символ табуляции)
  console.log(strings.raw[0]); // сырая строка: \t
}

showRaw`Line1\tLine2`;
```

Именно на этом основан встроенный тег `String.raw`:

```javascript
const path = String.raw`C:\Users\Alice\Documents`;
console.log(path); // C:\Users\Alice\Documents — слэши не экранированы

const regex = String.raw`\d+\.\d+`;
console.log(regex); // \d+\.\d+ — удобно для регулярных выражений
```

`String.raw` полезен везде, где обратный слэш должен остаться как есть: пути Windows, регулярные выражения, LaTeX-формулы.

## Тег возвращает не обязательно строку

Функция-тег может вернуть любое значение: объект, массив, функцию, DOM-элемент. Именно это делает механизм таким мощным.

```javascript
function toArray(strings, ...values) {
  return { strings, values };
}

const parsed = toArray`Name: ${"Alice"}, Age: ${30}`;
console.log(parsed.strings); // ['Name: ', ', Age: ', '']
console.log(parsed.values);  // ['Alice', 30]
```

## Практические применения

### Экранирование HTML

Один из классических примеров — защита от XSS при вставке пользовательских данных в HTML:

```javascript
function html(strings, ...values) {
  const escape = (str) =>
    String(str)
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#39;');

  return strings.reduce((result, str, i) => {
    return result + str + (values[i] !== undefined ? escape(values[i]) : '');
  }, '');
}

const userInput = '<script>alert("xss")</script>';
const markup = html`<div class="comment">${userInput}</div>`;
console.log(markup);
// <div class="comment">&lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;</div>
```

Статические части шаблона (написанные разработчиком) не экранируются — только динамические значения. Это точно соответствует модели безопасности: доверяем коду, не доверяем данным.

### Безопасные SQL-запросы

Тот же принцип применяется для защиты от SQL-инъекций. Вместо того чтобы подставлять значения напрямую в строку, тег передаёт их как параметры:

```javascript
function sql(strings, ...values) {
  const query = strings.reduce((text, str, i) => {
    return text + str + (values[i] !== undefined ? `$${i}` : '');
  }, '');

  return { query, params: values };
}

const userId = 42;
const role = 'admin';
const prepared = sql`SELECT * FROM users WHERE id = ${userId} AND role = ${role}`;

console.log(prepared.query);  // SELECT * FROM users WHERE id = $1 AND role = $2
console.log(prepared.params); // [42, 'admin']

// Передаём в библиотеку БД:
// db.query(prepared.query, prepared.params)
```

### Интернационализация (i18n)

Тегированные шаблоны удобны для перевода строк с подстановками:

```javascript
const translations = {
  ru: {
    'Hello, {0}! You have {1} messages.': 'Привет, {0}! У вас {1} сообщений.',
  },
  en: {
    'Hello, {0}! You have {1} messages.': 'Hello, {0}! You have {1} messages.',
  },
};

let currentLocale = 'ru';

function i18n(strings, ...values) {
  const template = strings.reduce((key, str, i) => {
    return key + str + (values[i] !== undefined ? `{${i}}` : '');
  }, '');

  const dict = translations[currentLocale] || {};
  const translated = dict[template] || template;

  return translated.replace(/\{(\d+)\}/g, (_, i) => {
    return values[Number(i)] !== undefined ? values[Number(i)] : '';
  });
}

const name = 'Алиса';
const count = 3;
console.log(i18n`Hello, ${name}! You have ${count} messages.`);
// Привет, Алиса! У вас 3 сообщений.
```

### Форматирование значений

Тег позволяет единообразно форматировать числа, даты и другие типы данных:

```javascript
function fmt(strings, ...values) {
  return strings.reduce((result, str, i) => {
    let value = values[i];
    if (value === undefined) return result + str;

    if (typeof value === 'number') {
      value = value.toLocaleString('ru-RU');
    } else if (value instanceof Date) {
      value = value.toLocaleDateString('ru-RU');
    }

    return result + str + value;
  }, '');
}

const price = 1234567.89;
const date = new Date('2024-03-15');
console.log(fmt`Цена: ${price} руб., дата: ${date}`);
// Цена: 1 234 567,89 руб., дата: 15.03.2024
```

### Отладочный тег

Полезный инструмент при разработке — тег, который логирует все значения:

```javascript
function debug(strings, ...values) {
  const result = strings.reduce((acc, str, i) => {
    if (values[i] !== undefined) {
      console.log(`[debug] значение ${i}:`, values[i]);
      return acc + str + JSON.stringify(values[i]);
    }
    return acc + str;
  }, '');

  return result;
}

const user = { name: 'Bob', age: 25 };
const active = true;
const msg = debug`User: ${user}, active: ${active}`;
// [debug] значение 0: { name: 'Bob', age: 25 }
// [debug] значение 1: true
```

## Вложенные шаблоны и теги

Тегированные шаблоны можно вкладывать друг в друга:

```javascript
function highlight(strings, ...values) {
  return strings.reduce((result, str, i) => {
    const val = values[i] !== undefined
      ? `<mark>${values[i]}</mark>`
      : '';
    return result + str + val;
  }, '');
}

const term = 'JavaScript';
const inner = highlight`изучаем ${term} вместе`;
const outer = html`<p>${inner}</p>`;
```

Обратите внимание: `inner` уже является строкой, поэтому при передаче в `html` он будет экранирован. Для корректной вложенности нужно помечать безопасные HTML-фрагменты (паттерн «safe string»).

## Особенности TemplateStringsArray

Массив `strings` заморожен (`Object.isFrozen(strings) === true`) и имеет постоянную ссылку для одного и того же места в коде. Это позволяет использовать `strings` как ключ кэша:

```javascript
const cache = new WeakMap();

function expensive(strings, ...values) {
  if (!cache.has(strings)) {
    // Компилируем шаблон один раз
    const compiled = compileTemplate(strings);
    cache.set(strings, compiled);
  }

  return cache.get(strings)(values);
}

function compileTemplate(strings) {
  return (values) =>
    strings.reduce((r, s, i) => r + s + (values[i] ?? ''), '');
}
```

Каждый вызов `expensive\`...\`` из одного места в коде передаёт один и тот же объект `strings` — движок V8 гарантирует это. Поэтому `WeakMap` с таким ключом работает как compile-time кэш.

## Тегированные шаблоны в популярных библиотеках

**styled-components** использует теги для CSS-in-JS:

```javascript
import styled from 'styled-components';

const Button = styled.button`
  background: ${(props) => props.primary ? '#0070f3' : '#fff'};
  color: ${(props) => props.primary ? '#fff' : '#0070f3'};
  padding: 0.5rem 1rem;
`;
```

Здесь значения в `${...}` — функции, получающие пропсы компонента. Тег `styled.button` вызывает их при рендере.

**graphql-tag** парсит GraphQL-запросы на этапе сборки:

```javascript
import gql from 'graphql-tag';

const QUERY = gql`
  query GetUser($id: ID!) {
    user(id: $id) {
      name
      email
    }
  }
`;
// QUERY — объект DocumentNode, не строка
```

## Подводные камни

**Тег вызывается без скобок.** Это не вызов функции с аргументом-строкой:

```javascript
// Так нельзя:
tag('hello'); // обычный вызов

// Так правильно:
tag`hello`;
```

**Пробелы и переносы строк попадают в strings.** Следите за форматированием многострочных шаблонов — лишние отступы окажутся в итоговой строке.

**Тип возвращаемого значения не ограничен строкой.** Если функция-тег вернёт объект, а результат передать туда, где ожидается строка, произойдёт неявное преобразование через `toString()`.

## Итог

Тегированные шаблонные строки — мощный механизм метапрограммирования в JavaScript. Функция-тег получает строковые фрагменты и интерполированные значения по отдельности, что открывает возможности недоступные обычной конкатенации: экранирование, безопасные запросы, компиляцию DSL, форматирование и кэширование.

Ключевые моменты:

- `strings.length === values.length + 1` — всегда
- `strings.raw` содержит строки без обработки escape-последовательностей
- Тег может вернуть любое значение, не только строку
- Один и тот же шаблон в коде всегда даёт один объект `strings` — удобно для кэширования
- `String.raw` — единственный встроенный тег в JavaScript

Чтобы глубже разобраться с шаблонными строками, всеми типами данных JavaScript и современным синтаксисом ES6+, посмотрите курс на PurpleSchool: https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=tagged-template-literals