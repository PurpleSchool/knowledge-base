---
metaTitle: "Прототипная цепочка JavaScript — как работает наследование"
metaDescription: "Разбираем прототипную цепочку JavaScript: как объекты наследуют свойства, как работает [[Prototype]], Object.create и цепочка поиска."
author: "Антон Ларичев"
title: "Прототипная цепочка в JavaScript"
preview: "Как JavaScript находит свойства и методы через цепочку прототипов — механика, примеры и практические паттерны."
---

## Что такое прототипная цепочка

В JavaScript каждый объект содержит скрытую ссылку на другой объект — его прототип. Когда вы обращаетесь к свойству объекта и оно не найдено, движок автоматически поднимается по этой цепочке прототипов вверх, пока не найдёт нужное свойство или не достигнет `null`.

Этот механизм и называется прототипной цепочкой. Он лежит в основе всего наследования в JavaScript — в том числе работы классов ES6, которые являются синтаксическим сахаром поверх прототипов.

## Внутренний слот [[Prototype]]

Каждый объект в JavaScript имеет внутренний слот `[[Prototype]]`. Получить к нему доступ можно несколькими способами.

### Object.getPrototypeOf

Стандартный и рекомендуемый способ чтения прототипа:

```javascript
const animal = { breathes: true };
const dog = Object.create(animal);

console.log(Object.getPrototypeOf(dog) === animal); // true
console.log(dog.breathes); // true — найдено в прототипе
```

### Свойство __proto__

Исторически браузеры предоставляли доступ через `__proto__`. Оно до сих пор поддерживается, но считается устаревшим:

```javascript
const cat = {};
cat.__proto__ = { meows: true };

console.log(cat.meows); // true
```

Для записи прототипа используйте `Object.setPrototypeOf` — это явный и безопасный API.

## Как работает поиск свойства

Когда вы обращаетесь к `obj.property`, движок выполняет следующие шаги:

1. Ищет `property` в самом объекте `obj`.
2. Если не найдено — переходит к `[[Prototype]]` объекта и ищет там.
3. Повторяет шаг 2, поднимаясь по цепочке.
4. Если цепочка заканчивается `null` и свойство не найдено — возвращает `undefined`.

```javascript
const base = {
  greet() {
    return `Hello from base`;
  }
};

const middle = Object.create(base);
middle.level = 'middle';

const top = Object.create(middle);
top.name = 'top';

console.log(top.name);    // 'top'   — собственное свойство
console.log(top.level);   // 'middle' — найдено в middle
console.log(top.greet()); // 'Hello from base' — найдено в base
console.log(top.missing); // undefined — не найдено нигде
```

Важно: поиск идёт только на чтение. При записи `top.level = 'new'` создаётся собственное свойство на `top` и прототип не затрагивается.

## Object.create — создание цепочки вручную

`Object.create(proto)` создаёт новый объект с указанным прототипом:

```javascript
const vehicleProto = {
  describe() {
    return `${this.brand} ${this.model}`;
  },
  start() {
    return `${this.brand} started`;
  }
};

const car = Object.create(vehicleProto);
car.brand = 'Toyota';
car.model = 'Camry';

console.log(car.describe()); // 'Toyota Camry'
console.log(car.start());    // 'Toyota started'
console.log(Object.getPrototypeOf(car) === vehicleProto); // true
```

Чтобы создать объект без прототипа совсем (чистый словарь), передайте `null`:

```javascript
const dict = Object.create(null);
dict.key = 'value';

console.log(dict.toString); // undefined — нет встроенных методов
```

## Prototype функций-конструкторов

Каждая функция в JavaScript автоматически получает свойство `prototype` — обычный объект. При вызове функции с `new` этот объект становится `[[Prototype]]` создаваемого экземпляра.

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
}

Person.prototype.greet = function() {
  return `Hi, I'm ${this.name}`;
};

Person.prototype.isAdult = function() {
  return this.age >= 18;
};

const alice = new Person('Alice', 25);
const bob = new Person('Bob', 16);

console.log(alice.greet());   // 'Hi, I'm Alice'
console.log(bob.isAdult());   // false

console.log(Object.getPrototypeOf(alice) === Person.prototype); // true
console.log(Object.getPrototypeOf(bob) === Person.prototype);   // true
```

Оба экземпляра разделяют один объект `Person.prototype` — методы не дублируются в памяти.

### Свойство constructor

Объект `prototype` по умолчанию содержит свойство `constructor`, указывающее обратно на функцию:

```javascript
console.log(Person.prototype.constructor === Person); // true
console.log(alice.constructor === Person); // true — найдено через прототип
```

Если вы полностью заменяете `prototype`, не забудьте восстановить `constructor`:

```javascript
Person.prototype = {
  constructor: Person, // явно восстанавливаем
  greet() {
    return `Hi, I'm ${this.name}`;
  }
};
```

## Наследование через прототипную цепочку

Классическое прототипное наследование между конструкторами:

```javascript
function Animal(name) {
  this.name = name;
}

Animal.prototype.breathe = function() {
  return `${this.name} breathes`;
};

function Dog(name, breed) {
  Animal.call(this, name); // вызов родительского конструктора
  this.breed = breed;
}

// Устанавливаем цепочку прототипов
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
  return `${this.name} barks`;
};

const rex = new Dog('Rex', 'German Shepherd');

console.log(rex.breathe()); // 'Rex breathes' — из Animal.prototype
console.log(rex.bark());    // 'Rex barks' — из Dog.prototype
console.log(rex.breed);     // 'German Shepherd' — собственное свойство

console.log(rex instanceof Dog);    // true
console.log(rex instanceof Animal); // true
```

Цепочка прототипов здесь: `rex` → `Dog.prototype` → `Animal.prototype` → `Object.prototype` → `null`.

## Классы ES6 и прототипы

Классы ES6 — это синтаксический сахар. Под капотом работает тот же прототипный механизм:

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }

  breathe() {
    return `${this.name} breathes`;
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);
    this.breed = breed;
  }

  bark() {
    return `${this.name} barks`;
  }
}

const rex = new Dog('Rex', 'German Shepherd');

console.log(rex.breathe()); // 'Rex breathes'
console.log(rex.bark());    // 'Rex barks'

// Прототипная цепочка та же самая:
console.log(Object.getPrototypeOf(rex) === Dog.prototype);           // true
console.log(Object.getPrototypeOf(Dog.prototype) === Animal.prototype); // true
```

Методы класса попадают в `prototype`, а не копируются в каждый экземпляр. `extends` выстраивает цепочку `[[Prototype]]` автоматически.

## Object.prototype — вершина цепочки

Почти все объекты в конце цепочки ссылаются на `Object.prototype`. Именно оттуда берутся методы `toString`, `hasOwnProperty`, `valueOf` и другие:

```javascript
const obj = { x: 1 };

console.log(obj.toString());          // '[object Object]'
console.log(obj.hasOwnProperty('x')); // true
console.log(obj.hasOwnProperty('toString')); // false — из прототипа

console.log(Object.getPrototypeOf(Object.prototype)); // null — конец цепочки
```

### hasOwnProperty и проверка собственных свойств

При итерации важно различать собственные свойства и унаследованные:

```javascript
const parent = { inherited: true };
const child = Object.create(parent);
child.own = 'yes';

for (const key in child) {
  console.log(key); // 'own', затем 'inherited'
}

for (const key in child) {
  if (Object.prototype.hasOwnProperty.call(child, key)) {
    console.log(key); // только 'own'
  }
}

// Современная альтернатива:
for (const key of Object.keys(child)) {
  console.log(key); // только 'own'
}
```

`Object.keys`, `Object.values`, `Object.entries` возвращают только собственные перечислимые свойства — прототип игнорируется.

## Теневые свойства (shadowing)

Когда объект определяет свойство с тем же именем, что и в прототипе, собственное свойство «закрывает» прототипное:

```javascript
const proto = {
  value: 10,
  describe() {
    return `value is ${this.value}`;
  }
};

const obj = Object.create(proto);

console.log(obj.value);    // 10 — из прототипа
console.log(obj.describe()); // 'value is 10'

obj.value = 42; // создаём собственное свойство

console.log(obj.value);    // 42 — собственное
console.log(proto.value);  // 10 — прототип не изменился
console.log(obj.describe()); // 'value is 42' — this указывает на obj
```

Это поведение является корнем распространённой ошибки с мутацией массивов и объектов, хранящихся в прототипе:

```javascript
const proto = { tags: [] };

const a = Object.create(proto);
const b = Object.create(proto);

a.tags.push('alpha'); // мутируем общий массив в прототипе!

console.log(b.tags); // ['alpha'] — b видит изменения a
```

Правило: примитивные значения в прототипе безопасны, объекты и массивы — нет. Инициализируйте их в конструкторе.

## instanceof и проверка цепочки

Оператор `instanceof` проверяет, встречается ли `Constructor.prototype` в цепочке прототипов объекта:

```javascript
class A {}
class B extends A {}
class C extends B {}

const c = new C();

console.log(c instanceof C); // true
console.log(c instanceof B); // true
console.log(c instanceof A); // true
console.log(c instanceof Object); // true

// Цепочка: c → C.prototype → B.prototype → A.prototype → Object.prototype → null
```

Для более надёжной проверки типа используйте `Object.prototype.toString.call`:

```javascript
console.log(Object.prototype.toString.call([]));   // '[object Array]'
console.log(Object.prototype.toString.call({}));   // '[object Object]'
console.log(Object.prototype.toString.call(null)); // '[object Null]'
```

## Производительность и прототипная цепочка

Поиск по длинной цепочке медленнее, чем обращение к собственному свойству. Несколько практических рекомендаций:

- Не создавайте цепочки глубиной более 3-4 уровней без необходимости.
- Если метод вызывается в горячем цикле, кэшируйте его в переменную.
- Не изменяйте `Object.prototype` — это влияет на все объекты в программе.
- Не используйте `delete` на унаследованных свойствах — он работает только с собственными.

```javascript
// Плохо в горячем цикле:
for (let i = 0; i < 1000000; i++) {
  arr[i].someMethod(); // поиск по цепочке каждый раз
}

// Лучше:
const method = SomeClass.prototype.someMethod;
for (let i = 0; i < 1000000; i++) {
  method.call(arr[i]);
}
```

## Итог

Прототипная цепочка — фундаментальный механизм JavaScript:

- Каждый объект имеет скрытую ссылку `[[Prototype]]` на другой объект или `null`.
- При поиске свойства движок последовательно проходит по цепочке вверх.
- `Object.create`, функции-конструкторы и классы ES6 — разные способы управления одним и тем же механизмом.
- Мутация объектов из прототипа влияет на все экземпляры — инициализируйте изменяемые данные в конструкторе.
- `Object.keys` и `hasOwnProperty` позволяют работать только с собственными свойствами.

Глубокое понимание прототипов делает код предсказуемым и помогает разбираться в поведении любых JavaScript-фреймворков.

Чтобы освоить JavaScript с нуля до уверенного уровня, включая прототипы, замыкания и асинхронность, приходите на курс [JavaScript на PurpleSchool](https://purpleschool.ru/course/javascript?utm_source=knowledgebase&utm_medium=text&utm_campaign=javascript-prototype-chain).