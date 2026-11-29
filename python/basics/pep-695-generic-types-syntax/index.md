---
metaTitle: "PEP 695 Python: новый синтаксис generics (Python 3.12)"
metaDescription: "PEP 695 в Python 3.12: новый синтаксис обобщённых типов, type alias, TypeVar. Примеры, сравнение со старым подходом."
author: "Антон Ларичев"
title: "Python PEP 695: новый синтаксис обобщённых типов"
preview: "Разбираем PEP 695 — новый лаконичный синтаксис для обобщённых классов, функций и псевдонимов типов, появившийся в Python 3.12."
---

## Что такое PEP 695 и зачем он нужен

PEP 695 — это предложение по улучшению Python, принятое в версии 3.12. Оно вводит новый, более краткий синтаксис для объявления обобщённых типов (generics), псевдонимов типов (type aliases) и переменных типов (TypeVar).

До Python 3.12 написание обобщённого кода требовало большого количества шаблонного кода: явного импорта `TypeVar`, `Generic`, `TypeAlias` из модуля `typing`, а сами объявления выглядели громоздко даже для простых случаев. PEP 695 устраняет эту проблему, встраивая поддержку generics непосредственно в синтаксис языка.

## Переменные типов до Python 3.12

Чтобы понять ценность нового синтаксиса, посмотрим на то, как generics писались раньше.

```python
from typing import TypeVar, Generic, TypeAlias

T = TypeVar("T")
K = TypeVar("K")
V = TypeVar("V")


class Stack(Generic[T]):
    def __init__(self) -> None:
        self._items: list[T] = []

    def push(self, item: T) -> None:
        self._items.append(item)

    def pop(self) -> T:
        return self._items.pop()

    def is_empty(self) -> bool:
        return len(self._items) == 0


def first(lst: list[T]) -> T:
    return lst[0]


Vector: TypeAlias = list[float]
```

Уже для такого простого примера нужно:
1. Импортировать `TypeVar`, `Generic`, `TypeAlias`.
2. Явно объявить переменные типов (`T = TypeVar("T")`) — причём имя переменной и строка внутри `TypeVar` должны совпадать.
3. Наследоваться от `Generic[T]` в определении класса.

Это не критично для небольших файлов, но в больших кодовых базах с десятками обобщённых типов шаблонный код накапливается и мешает читаемости.

## Новый синтаксис в Python 3.12

### Обобщённые функции

С PEP 695 переменные типов объявляются прямо в квадратных скобках после имени функции:

```python
def first[T](lst: list[T]) -> T:
    return lst[0]


def zip_items[K, V](keys: list[K], values: list[V]) -> list[tuple[K, V]]:
    return list(zip(keys, values))
```

Переменная типа `T` теперь существует только в области видимости этой функции — не нужно определять её на уровне модуля. Нет риска случайно использовать не ту переменную из другого места файла.

### Обобщённые классы

Квадратные скобки перемещаются после имени класса, а наследование от `Generic` больше не требуется:

```python
class Stack[T]:
    def __init__(self) -> None:
        self._items: list[T] = []

    def push(self, item: T) -> None:
        self._items.append(item)

    def pop(self) -> T:
        return self._items.pop()

    def is_empty(self) -> bool:
        return len(self._items) == 0


class Pair[K, V]:
    def __init__(self, key: K, value: V) -> None:
        self.key = key
        self.value = value

    def swap(self) -> "Pair[V, K]":
        return Pair(self.value, self.key)
```

Использование такого класса не изменилось:

```python
stack: Stack[int] = Stack()
stack.push(1)
stack.push(2)
print(stack.pop())  # 2

pair = Pair("name", 42)
swapped = pair.swap()  # Pair[int, str]
```

### Псевдонимы типов

Ключевое слово `type` создаёт явный псевдоним типа. Раньше присваивание вида `Vector = list[float]` было просто переменной — статические анализаторы догадывались о намерении по контексту или по аннотации `TypeAlias`. Теперь намерение выражается синтаксически:

```python
type Vector = list[float]
type Matrix = list[Vector]
type Callback = (int, str) -> bool
```

Псевдонимы также могут быть обобщёнными:

```python
type Pair[T] = tuple[T, T]
type Tree[T] = T | list["Tree[T]"]
```

Важное отличие от старого `TypeAlias`: `type` создаёт «ленивый» псевдоним — правая часть вычисляется только при обращении, а не в момент определения. Это позволяет использовать рекурсивные и форвард-референс типы без кавычек.

## Ограничения и протоколы

### Ограничения типов (constraints)

Старый `TypeVar` поддерживал ограничения через именованный аргумент `bound` или через перечисление допустимых типов. Новый синтаксис делает это через двоеточие:

```python
# Ограничение сверху (bound) — T должен быть подтипом Sized
def get_length[T: Sized](item: T) -> int:
    return len(item)


# Перечисление допустимых типов
def add[T: (int, float)](a: T, b: T) -> T:
    return a + b
```

Ограничение `T: SomeClass` означает, что `T` должен быть `SomeClass` или его подклассом — эквивалент `TypeVar("T", bound=SomeClass)`.

Ограничение `T: (TypeA, TypeB)` — перечисление: `T` может быть только `TypeA` или `TypeB` — эквивалент `TypeVar("T", TypeA, TypeB)`.

### Пример с протоколом

```python
from typing import Protocol


class Comparable(Protocol):
    def __lt__(self, other: "Comparable") -> bool: ...


def minimum[T: Comparable](items: list[T]) -> T:
    result = items[0]
    for item in items[1:]:
        if item < result:
            result = item
    return result


print(minimum([3, 1, 4, 1, 5]))  # 1
print(minimum(["banana", "apple", "cherry"]))  # apple
```

## ParamSpec и TypeVarTuple

PEP 695 также добавляет новый синтаксис для `ParamSpec` (для захвата сигнатуры функции) и `TypeVarTuple` (для вариадических обобщений).

### ParamSpec

`**P` внутри квадратных скобок объявляет `ParamSpec`:

```python
from typing import Callable


def logged[**P, R](func: Callable[P, R]) -> Callable[P, R]:
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Done {func.__name__}")
        return result
    return wrapper


@logged
def greet(name: str, greeting: str = "Hello") -> str:
    return f"{greeting}, {name}!"


print(greet("Alice"))           # Hello, Alice!
print(greet("Bob", "Hi"))       # Hi, Bob!
```

### TypeVarTuple

`*Ts` объявляет `TypeVarTuple` — переменное количество параметров типа:

```python
def broadcast[*Shape](array: tuple[*Shape]) -> tuple[*Shape]:
    return array


type Shape2D = tuple[int, int]
type Shape3D = tuple[int, int, int]
```

`TypeVarTuple` особенно полезен при работе с многомерными массивами (например, в библиотеках типа NumPy), где форма тензора описывается последовательностью целых чисел.

## Совместимость со старым кодом

Новый синтаксис работает параллельно со старым. Классы и функции, написанные с `TypeVar` и `Generic` из модуля `typing`, продолжают работать в Python 3.12. Это означает, что можно постепенно мигрировать существующий код.

```python
# Старый стиль — по-прежнему работает
from typing import TypeVar, Generic

T_old = TypeVar("T_old")

class OldStack(Generic[T_old]):
    ...


# Новый стиль
class NewStack[T]:
    ...
```

Однако **нельзя смешивать** оба стиля в одном объявлении. Нельзя написать `class Foo[T](Generic[T])` — это синтаксическая ошибка.

## Полный пример: обобщённый репозиторий

Рассмотрим практический пример — паттерн Repository с новым синтаксисом:

```python
from typing import Protocol


class Identifiable(Protocol):
    @property
    def id(self) -> int: ...


type EntityList[E] = list[E]


class Repository[E: Identifiable]:
    def __init__(self) -> None:
        self._store: dict[int, E] = {}

    def save(self, entity: E) -> None:
        self._store[entity.id] = entity

    def find_by_id(self, entity_id: int) -> E | None:
        return self._store.get(entity_id)

    def find_all(self) -> EntityList[E]:
        return list(self._store.values())

    def delete(self, entity_id: int) -> bool:
        if entity_id in self._store:
            del self._store[entity_id]
            return True
        return False


from dataclasses import dataclass


@dataclass
class User:
    id: int
    name: str
    email: str


@dataclass
class Product:
    id: int
    title: str
    price: float


user_repo: Repository[User] = Repository()
product_repo: Repository[Product] = Repository()

user_repo.save(User(1, "Alice", "alice@example.com"))
user_repo.save(User(2, "Bob", "bob@example.com"))

print(user_repo.find_by_id(1))   # User(id=1, name='Alice', ...)
print(user_repo.find_all())       # [User(...), User(...)]

product_repo.save(Product(10, "Laptop", 999.99))
print(product_repo.find_by_id(10))  # Product(id=10, ...)
```

Статический анализатор теперь точно знает, что `user_repo.find_all()` возвращает `list[User]`, а не просто `list[Any]`.

## Что даёт новый синтаксис на практике

**Меньше импортов.** Не нужно тянуть `TypeVar`, `Generic`, `TypeAlias` из `typing` для каждого файла с обобщёнными типами.

**Правильная область видимости.** Переменная типа `T`, объявленная в `def foo[T]`, не доступна за пределами функции. Это предотвращает случайное переиспользование переменных типов между не связанными определениями.

**Читаемость.** `class Stack[T]` читается как «Stack параметризованный T» — это естественнее, чем `class Stack(Generic[T])`.

**Поддержка инструментами.** Mypy, Pyright и Pylance уже поддерживают новый синтаксис начиная с версий, совместимых с Python 3.12.

**Ленивые псевдонимы.** `type Tree[T] = T | list["Tree[T]"]` работает без кавычек и форвард-референс хаков благодаря отложенному вычислению.

## Когда стоит переходить

Если проект поддерживает только Python 3.12+, новый синтаксис предпочтителен для всего нового кода. Если нужна совместимость с Python 3.11 и ниже — используйте старый стиль через `typing`, новый синтаксис там недоступен.

Проверить версию интерпретатора:

```bash
python --version
# Python 3.12.x
```

В `pyproject.toml` можно зафиксировать минимальную версию:

```toml
[project]
requires-python = ">=3.12"
```

---

Полноценное погружение в систему типов Python, современные паттерны и практику написания production-кода — в курсе [Python на PurpleSchool](https://purpleschool.ru/course/python?utm_source=knowledgebase&utm_medium=text&utm_campaign=pep-695-generic-types-syntax).