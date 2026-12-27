---
metaTitle: "Dunder-методы Python: полное руководство"
metaDescription: "Что такое dunder-методы в Python, как их использовать для перегрузки операторов, создания итераторов и контекстных менеджеров. Примеры и практика."
author: "Антон Ларичев"
title: "Dunder-методы в Python"
preview: "Dunder-методы позволяют классам Python вести себя как встроенные типы — поддерживать операторы, итерацию и управление контекстом."
---

## Что такое dunder-методы

Dunder-методы (от **double underscore** — двойное подчёркивание) — это специальные методы Python, имена которых начинаются и заканчиваются двумя символами подчёркивания: `__init__`, `__str__`, `__add__` и т.д. Их также называют **магическими методами** или **специальными методами**.

Интерпретатор Python вызывает их неявно в ответ на определённые операции. Когда вы пишете `a + b`, Python на самом деле вызывает `a.__add__(b)`. Когда вы используете `len(obj)`, вызывается `obj.__len__()`.

Blагодаря dunder-методам ваши классы могут вести себя так же, как встроенные типы — числа, строки, списки.

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

v1 = Vector(1, 2)
v2 = Vector(3, 4)
print(v1 + v2)  # Vector(4, 6)
```

## Инициализация и представление объектов

### __new__ и __init__

`__new__` создаёт экземпляр класса (вызывается до `__init__`), а `__init__` инициализирует его. В большинстве случаев переопределять `__new__` не нужно — он используется при создании иммутабельных типов или паттерна Singleton.

```python
class Singleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

a = Singleton()
b = Singleton()
print(a is b)  # True
```

`__init__` принимает уже созданный объект (`self`) и задаёт его начальное состояние:

```python
class User:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age
```

### __str__ и __repr__

Оба метода возвращают строковое представление объекта, но для разных целей:

- `__str__` — читаемое представление для пользователя, вызывается через `str()` и `print()`
- `__repr__` — однозначное представление для разработчика, вызывается в REPL и через `repr()`

Правило: `__repr__` должен содержать достаточно информации, чтобы воссоздать объект.

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Point({self.x!r}, {self.y!r})"

    def __str__(self):
        return f"({self.x}, {self.y})"

p = Point(1, 2)
print(p)        # (1, 2)       — вызывает __str__
print(repr(p))  # Point(1, 2)  — вызывает __repr__
```

Если определён только `__repr__`, он используется вместо `__str__`.

## Операторы сравнения

Python предоставляет шесть dunder-методов для операторов сравнения:

| Метод | Оператор |
|---|---|
| `__eq__` | `==` |
| `__ne__` | `!=` |
| `__lt__` | `<` |
| `__le__` | `<=` |
| `__gt__` | `>` |
| `__ge__` | `>=` |

```python
from functools import total_ordering

@total_ordering
class Temperature:
    def __init__(self, celsius: float):
        self.celsius = celsius

    def __eq__(self, other):
        if not isinstance(other, Temperature):
            return NotImplemented
        return self.celsius == other.celsius

    def __lt__(self, other):
        if not isinstance(other, Temperature):
            return NotImplemented
        return self.celsius < other.celsius

t1 = Temperature(100)
t2 = Temperature(20)

print(t1 > t2)   # True
print(t1 <= t2)  # False
print(sorted([t1, t2]))  # работает автоматически
```

Декоратор `@total_ordering` из стандартной библиотеки позволяет определить только `__eq__` и один из методов сравнения — остальные будут выведены автоматически.

Возврат `NotImplemented` (не `NotImplementedError`) сигнализирует Python попробовать отражённую операцию у другого объекта.

## Арифметические операторы

```python
class Money:
    def __init__(self, amount: float, currency: str = "RUB"):
        self.amount = amount
        self.currency = currency

    def __add__(self, other):
        if self.currency != other.currency:
            raise ValueError("Нельзя складывать разные валюты")
        return Money(self.amount + other.amount, self.currency)

    def __sub__(self, other):
        if self.currency != other.currency:
            raise ValueError("Нельзя вычитать разные валюты")
        return Money(self.amount - other.amount, self.currency)

    def __mul__(self, factor: float):
        return Money(self.amount * factor, self.currency)

    def __rmul__(self, factor: float):
        return self.__mul__(factor)

    def __repr__(self):
        return f"{self.amount:.2f} {self.currency}"

price = Money(1000)
tax = Money(200)
total = price + tax
print(total)        # 1200.00 RUB
print(total * 1.1)  # 1320.00 RUB
print(2 * price)    # 2000.00 RUB — работает через __rmul__
```

`__rmul__` (reflected multiply) вызывается, когда левый операнд не умеет выполнить операцию. `2 * price` сначала пробует `int.__mul__(2, price)` — не получается, затем вызывает `price.__rmul__(2)`.

Аналогичные отражённые методы есть для всех арифметических операторов: `__radd__`, `__rsub__`, `__rtruediv__` и т.д.

## Работа с коллекциями

### Протокол последовательности

Чтобы класс вёл себя как список или кортеж, нужно реализовать `__len__` и `__getitem__`:

```python
class NumberRange:
    def __init__(self, start: int, stop: int):
        self.start = start
        self.stop = stop

    def __len__(self):
        return self.stop - self.start

    def __getitem__(self, index):
        if isinstance(index, slice):
            indices = range(*index.indices(len(self)))
            return [self.start + i for i in indices]
        if index < 0:
            index += len(self)
        if not 0 <= index < len(self):
            raise IndexError("Индекс вне диапазона")
        return self.start + index

    def __contains__(self, value):
        return self.start <= value < self.stop

r = NumberRange(1, 10)
print(len(r))      # 9
print(r[0])        # 1
print(r[-1])       # 9
print(r[2:5])      # [3, 4, 5]
print(5 in r)      # True
```

`__contains__` определяет поведение оператора `in`. Если его не реализовать, Python перебирает все элементы через `__iter__` или `__getitem__` — это работает, но медленнее.

### Протокол маппинга

Для словарёподобных объектов используют `__getitem__`, `__setitem__` и `__delitem__`:

```python
class TypedDict:
    def __init__(self, value_type: type):
        self._data = {}
        self._type = value_type

    def __setitem__(self, key, value):
        if not isinstance(value, self._type):
            raise TypeError(f"Ожидается {self._type.__name__}, получено {type(value).__name__}")
        self._data[key] = value

    def __getitem__(self, key):
        return self._data[key]

    def __delitem__(self, key):
        del self._data[key]

    def __len__(self):
        return len(self._data)

    def __repr__(self):
        return f"TypedDict({self._type.__name__}, {self._data})"

d = TypedDict(int)
d["age"] = 25
d["score"] = 100
print(d["age"])  # 25
# d["name"] = "Alice"  # TypeError
```

## Итерация

Для создания итерируемого объекта нужен метод `__iter__`, возвращающий итератор. Итератор реализует `__next__`, возвращающий следующий элемент или бросающий `StopIteration`.

```python
class Fibonacci:
    def __init__(self, limit: int):
        self.limit = limit

    def __iter__(self):
        a, b = 0, 1
        while a <= self.limit:
            yield a
            a, b = b, a + b

for n in Fibonacci(100):
    print(n, end=" ")
# 0 1 1 2 3 5 8 13 21 34 55 89
```

Классы с `__iter__` автоматически поддерживают `for`, распаковку, `list()`, `sum()`, `min()`, `max()` и другие встроенные функции.

Если нужен многократно используемый итератор, `__iter__` должен возвращать новый объект при каждом вызове. `yield` в `__iter__` делает это автоматически.

## Контекстные менеджеры

`__enter__` и `__exit__` позволяют использовать объект в блоке `with`:

```python
import time

class Timer:
    def __enter__(self):
        self._start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.elapsed = time.perf_counter() - self._start
        return False  # не подавлять исключения

with Timer() as t:
    total = sum(range(1_000_000))

print(f"Выполнено за {t.elapsed:.4f} сек")
```

`__exit__` получает информацию об исключении (`exc_type`, `exc_val`, `exc_tb`). Если метод возвращает `True`, исключение подавляется. Возврат `False` или `None` позволяет исключению распространиться дальше.

```python
class ManagedFile:
    def __init__(self, path: str, mode: str = "r"):
        self.path = path
        self.mode = mode

    def __enter__(self):
        self._file = open(self.path, self.mode)
        return self._file

    def __exit__(self, exc_type, exc_val, exc_tb):
        self._file.close()
        return False

with ManagedFile("/tmp/test.txt", "w") as f:
    f.write("Привет!")
```

## Вызываемые объекты

`__call__` делает экземпляр класса вызываемым, как функцию:

```python
class Multiplier:
    def __init__(self, factor: float):
        self.factor = factor

    def __call__(self, value: float) -> float:
        return value * self.factor

double = Multiplier(2)
triple = Multiplier(3)

print(double(5))   # 10.0
print(triple(5))   # 15.0
print(callable(double))  # True
```

Это полезно при создании декораторов-классов или объектов с изменяемым поведением:

```python
class Memoize:
    def __init__(self, func):
        self.func = func
        self._cache = {}

    def __call__(self, *args):
        if args not in self._cache:
            self._cache[args] = self.func(*args)
        return self._cache[args]

@Memoize
def fibonacci(n: int) -> int:
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(50))  # 12586269025
```

## Дескрипторы атрибутов

Если нужно контролировать доступ к атрибутам всего класса, используют `__getattr__`, `__setattr__`, `__delattr__`:

```python
class Validated:
    def __setattr__(self, name, value):
        validators = getattr(self.__class__, f"_validate_{name}", None)
        if validators:
            validators(value)
        super().__setattr__(name, value)

    @staticmethod
    def _validate_age(value):
        if not isinstance(value, int) or value < 0:
            raise ValueError(f"age должен быть неотрицательным целым числом, получено: {value!r}")

class Person(Validated):
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age

p = Person("Иван", 30)
print(p.age)  # 30
# p.age = -5  # ValueError
```

`__getattr__` вызывается только когда атрибут не найден обычным способом. `__getattribute__` вызывается при любом обращении к атрибуту — переопределять его нужно крайне осторожно.

## Практический пример: класс Matrix

Объединим несколько dunder-методов в одном реальном примере:

```python
class Matrix:
    def __init__(self, rows: list[list[float]]):
        self._rows = rows
        self.height = len(rows)
        self.width = len(rows[0]) if rows else 0

    def __repr__(self):
        rows = "\n".join(" ".join(f"{v:6.2f}" for v in row) for row in self._rows)
        return f"Matrix(\n{rows}\n)"

    def __add__(self, other):
        if self.height != other.height or self.width != other.width:
            raise ValueError("Размеры матриц должны совпадать")
        result = [
            [self._rows[i][j] + other._rows[i][j] for j in range(self.width)]
            for i in range(self.height)
        ]
        return Matrix(result)

    def __mul__(self, other):
        if isinstance(other, (int, float)):
            return Matrix([[v * other for v in row] for row in self._rows])
        if self.width != other.height:
            raise ValueError("Несовместимые размеры для умножения")
        result = [
            [
                sum(self._rows[i][k] * other._rows[k][j] for k in range(self.width))
                for j in range(other.width)
            ]
            for i in range(self.height)
        ]
        return Matrix(result)

    def __getitem__(self, index):
        row, col = index
        return self._rows[row][col]

    def __len__(self):
        return self.height

    def __eq__(self, other):
        return self._rows == other._rows

m1 = Matrix([[1, 2], [3, 4]])
m2 = Matrix([[5, 6], [7, 8]])

print(m1 + m2)
# Matrix(
#   6.00  8.00
#  10.00 12.00
# )

print(m1 * 2)
print(m1[0, 1])  # 2.0
```

## Таблица основных dunder-методов

| Категория | Метод | Когда вызывается |
|---|---|---|
| Создание | `__new__`, `__init__`, `__del__` | Создание, инициализация, удаление |
| Представление | `__repr__`, `__str__`, `__format__` | `repr()`, `str()`, f-строки |
| Сравнение | `__eq__`, `__lt__`, `__le__`, `__gt__`, `__ge__` | `==`, `<`, `<=`, `>`, `>=` |
| Арифметика | `__add__`, `__sub__`, `__mul__`, `__truediv__` | `+`, `-`, `*`, `/` |
| Коллекции | `__len__`, `__getitem__`, `__setitem__`, `__contains__` | `len()`, `[]`, `in` |
| Итерация | `__iter__`, `__next__` | `for`, распаковка |
| Контекст | `__enter__`, `__exit__` | `with` |
| Вызов | `__call__` | `obj()` |
| Атрибуты | `__getattr__`, `__setattr__`, `__delattr__` | `.attr`, `.attr = v`, `del .attr` |
| Хэширование | `__hash__` | `hash()`, использование в `set`/`dict` |
| Булево | `__bool__` | `bool()`, `if obj:` |

Полный список dunder-методов доступен в [официальной документации Python](https://docs.python.org/3/reference/datamodel.html).

---

Чтобы освоить Python на практике и научиться писать идиоматичный объектно-ориентированный код, пройдите курс [Python-разработчик](https://purpleschool.ru/course/python?utm_source=knowledgebase&utm_medium=text&utm_campaign=python-dunder-methods) на PurpleSchool.