---
metaTitle: "Перегрузка функций в TypeScript — полное руководство"
metaDescription: "Как работает перегрузка функций в TypeScript: синтаксис, сигнатуры, примеры с методами классов и отличия от union-типов."
author: "Антон Ларичев"
title: "Перегрузка функций в TypeScript"
preview: "Разбираем механизм перегрузки функций в TypeScript: зачем он нужен, как правильно объявлять сигнатуры и какие ошибки чаще всего допускают."
---

## Что такое перегрузка функций

Пеregрузка функций (function overloads) — это возможность объявить одну и ту же функцию с несколькими различными сигнатурами вызова. TypeScript использует эти сигнатуры для проверки типов на стороне вызывающего кода, а реализация при этом остаётся одна.

Такой подход позволяет точно описать, какие комбинации аргументов допустимы и что функция вернёт в каждом из случаев — без потери типобезопасности.

## Зачем это нужно

Рассмотрим ситуацию: функция принимает либо строку, либо массив строк и возвращает результат разного типа в зависимости от входных данных.

Наивное решение через union-тип выглядит так:

```typescript
function format(input: string | string[]): string | string[] {
  if (Array.isArray(input)) {
    return input.map(s => s.trim());
  }
  return input.trim();
}

const result = format('  hello  ');
// result: string | string[] — TypeScript не знает, что это string
console.log(result.toUpperCase()); // Ошибка: Property 'toUpperCase' does not exist on type 'string | string[]'
```

TypeScript не может сузить тип результата, потому что сигнатура говорит: «верну либо то, либо другое». Перегрузки решают эту проблему напрямую.

## Синтаксис перегрузок

Объявление перегрузок состоит из двух частей:

1. **Сигнатуры перегрузок** — несколько объявлений функции без тела.
2. **Сигнатура реализации** — одно объявление с телом, которое должно быть совместимо со всеми сигнатурами выше.

```typescript
// Сигнатуры перегрузок
function format(input: string): string;
function format(input: string[]): string[];

// Сигнатура реализации
function format(input: string | string[]): string | string[] {
  if (Array.isArray(input)) {
    return input.map(s => s.trim());
  }
  return input.trim();
}

const a = format('  hello  ');   // тип: string
const b = format(['  a ', ' b']); // тип: string[]
```

Теперь TypeScript точно знает: если передали строку — получите строку, если массив — получите массив.

### Важное правило

Сигнатура реализации **не видна** вызывающему коду. Она нужна только внутри функции. Вызвать функцию с аргументами, которые подходят только под сигнатуру реализации, но не под ни одну из перегрузок — нельзя.

```typescript
function format(input: string): string;
function format(input: string[]): string[];
function format(input: string | string[]): string | string[] {
  // ...
}

// Ошибка: нет подходящей перегрузки для string | string[]
const val: string | string[] = '  test  ';
format(val);
```

Чтобы это исправить, нужно добавить третью перегрузку:

```typescript
function format(input: string): string;
function format(input: string[]): string[];
function format(input: string | string[]): string | string[];
function format(input: string | string[]): string | string[] {
  if (Array.isArray(input)) {
    return input.map(s => s.trim());
  }
  return input.trim();
}
```

## Перегрузки с разным числом аргументов

Пеregрузки активно применяют, когда функция принимает опциональные аргументы с изменяющейся семантикой.

```typescript
function createDate(timestamp: number): Date;
function createDate(year: number, month: number, day: number): Date;
function createDate(yearOrTimestamp: number, month?: number, day?: number): Date {
  if (month !== undefined && day !== undefined) {
    return new Date(yearOrTimestamp, month - 1, day);
  }
  return new Date(yearOrTimestamp);
}

const d1 = createDate(1700000000000);   // из unix-timestamp
const d2 = createDate(2024, 3, 15);      // год, месяц, день

// Ошибка: нет перегрузки с двумя аргументами
const d3 = createDate(2024, 3);
```

Без перегрузок вызов `createDate(2024, 3)` был бы допустим — TypeScript посчитал бы `day` просто не переданным. Перегрузки позволяют явно запретить такую комбинацию.

## Перегрузки методов в классах

Методы классов поддерживают перегрузки по той же схеме.

```typescript
class Logger {
  log(message: string): void;
  log(messages: string[]): void;
  log(level: 'info' | 'warn' | 'error', message: string): void;
  log(
    messageOrLevel: string | string[],
    message?: string
  ): void {
    if (Array.isArray(messageOrLevel)) {
      messageOrLevel.forEach(m => console.log(m));
      return;
    }
    if (message !== undefined) {
      console.log(`[${messageOrLevel.toUpperCase()}] ${message}`);
      return;
    }
    console.log(messageOrLevel);
  }
}

const logger = new Logger();
logger.log('Simple message');
logger.log(['Line 1', 'Line 2']);
logger.log('error', 'Something went wrong');
```

## Перегрузки и возвращаемые типы

Одно из главных применений перегрузок — связать тип аргумента с типом возвращаемого значения. Это называется **условным поведением по типу**.

```typescript
function parse(value: string): number;
function parse(value: number): string;
function parse(value: string | number): string | number {
  if (typeof value === 'string') {
    return Number(value);
  }
  return String(value);
}

const num = parse('42');   // тип: number
const str = parse(42);     // тип: string
```

Сравните с вариантом без перегрузок:

```typescript
function parse(value: string | number): string | number {
  if (typeof value === 'string') {
    return Number(value);
  }
  return String(value);
}

const num = parse('42');   // тип: string | number — приходится приводить вручную
```

## Перегрузки против дженериков

Прежде чем писать перегрузки, стоит проверить: не решает ли задачу дженерик?

```typescript
// Перегрузки
function identity(value: string): string;
function identity(value: number): number;
function identity(value: string | number): string | number {
  return value;
}

// Дженерик — проще и выразительнее
function identity<T>(value: T): T {
  return value;
}
```

Дженерики подходят, когда поведение функции одинаково для всех типов, а тип результата просто повторяет тип аргумента. Перегрузки нужны, когда **логика внутри** функции меняется в зависимости от типа.

```typescript
// Здесь дженерик не поможет: логика разная для string и string[]
function wrap(value: string): string[];
function wrap(value: string[]): string;
function wrap(value: string | string[]): string | string[] {
  return Array.isArray(value) ? value.join(', ') : [value];
}

const arr = wrap('hello');           // string[]
const str = wrap(['a', 'b', 'c']);   // string
```

## Частые ошибки

### Несовместимая сигнатура реализации

Сигнатура реализации должна принимать все варианты параметров из перегрузок:

```typescript
function greet(name: string): string;
function greet(age: number): string;
// Ошибка: параметр реализации имеет тип string, но должен принимать и number
function greet(name: string): string {
  return `Hello, ${name}`;
}
```

Правильно:

```typescript
function greet(name: string): string;
function greet(age: number): string;
function greet(nameOrAge: string | number): string {
  if (typeof nameOrAge === 'number') {
    return `You are ${nameOrAge} years old`;
  }
  return `Hello, ${nameOrAge}`;
}
```

### Порядок перегрузок имеет значение

TypeScript проверяет перегрузки **сверху вниз** и выбирает первую подходящую. Более конкретные перегрузки должны идти раньше более общих.

```typescript
function process(value: string): string;
function process(value: any): any; // слишком широкая — ставить последней
function process(value: string | any): any {
  return value;
}

// Если поменять местами, строка всегда попадёт под any:
function process(value: any): any; // всегда срабатывает первой
function process(value: string): string; // никогда не достигается
function process(value: any): any {
  return value;
}
```

### Слишком много перегрузок вместо дженерика

```typescript
// Плохо: дублирование
function first(arr: string[]): string;
function first(arr: number[]): number;
function first(arr: boolean[]): boolean;
function first(arr: any[]): any {
  return arr[0];
}

// Хорошо: дженерик
function first<T>(arr: T[]): T {
  return arr[0];
}
```

## Перегрузки в интерфейсах и типах

Пеregрузки можно объявлять не только для функций, но и в интерфейсах и псевдонимах типов — это полезно при описании сторонних библиотек или колбэков.

```typescript
interface Formatter {
  (value: string): string;
  (value: number): string;
  (value: Date): string;
}

const format: Formatter = (value: string | number | Date): string => {
  if (value instanceof Date) {
    return value.toISOString();
  }
  return String(value);
};

const r1 = format('hello');         // string
const r2 = format(42);              // string
const r3 = format(new Date());      // string
```

```typescript
type EventHandler = {
  (event: MouseEvent): void;
  (event: KeyboardEvent): void;
};

const handler: EventHandler = (event: MouseEvent | KeyboardEvent): void => {
  console.log(event.type);
};
```

## Реальный пример: обёртка над fetch

Практический пример — типизация утилиты для запросов, которая ведёт себя по-разному в зависимости от переданных параметров.

```typescript
interface RequestOptions {
  headers?: Record<string, string>;
  timeout?: number;
}

async function request(url: string): Promise<Response>;
async function request(url: string, options: RequestOptions): Promise<Response>;
async function request<T>(url: string, options: RequestOptions, schema: (data: unknown) => T): Promise<T>;
async function request<T>(
  url: string,
  options?: RequestOptions,
  schema?: (data: unknown) => T
): Promise<Response | T> {
  const response = await fetch(url, {
    headers: options?.headers,
    signal: options?.timeout
      ? AbortSignal.timeout(options.timeout)
      : undefined,
  });

  if (schema) {
    const data = await response.json();
    return schema(data);
  }

  return response;
}

// Использование
const raw = await request('https://api.example.com/data');
// raw: Response

const typed = await request(
  'https://api.example.com/users',
  { timeout: 5000 },
  (data) => data as { id: number; name: string }[]
);
// typed: { id: number; name: string }[]
```

## Итог

Пеregрузка функций в TypeScript — инструмент для точного описания нескольких допустимых сигнатур вызова одной функции. Основные правила:

- Сигнатуры перегрузок идут до реализации и не содержат тела.
- Сигнатура реализации должна быть совместима со всеми перегрузками, но сама по себе недоступна вызывающему коду.
- Более конкретные перегрузки должны быть выше более общих.
- Если задачу решает дженерик — предпочтите его перегрузкам.
- Перегрузки работают и в методах классов, и в интерфейсах, и в псевдонимах типов.

Для глубокого изучения TypeScript, включая систему типов, дженерики и продвинутые паттерны, смотрите курс на PurpleSchool: https://purpleschool.ru/course/typescript?utm_source=knowledgebase&utm_medium=text&utm_campaign=function-overloads