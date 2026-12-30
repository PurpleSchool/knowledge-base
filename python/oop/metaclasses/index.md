---
metaTitle: "Метаклассы в Python: полное руководство"
metaDescription: "Что такое метаклассы в Python, как работает type(), создание кастомных метаклассов и практические примеры применения."
author: "Антон Ларичев"
title: "Метаклассы в Python"
preview: "Метаклассы — это классы, экземплярами которых являются другие классы. Разбираем механику type(), создание собственных метаклассов и реальные сценарии использования."
---

## Что такое метаклассы

В Python всё является объектом — в том числе сами классы. Если обычный класс описывает поведение своих экземпляров, то метакласс описывает поведение классов. Иными словами, метакласс — это «класс класса».

Проверить это можно прямо в интерпретаторе:

```python
class MyClass:
    pass

print(type(42))       # <class 'int'>
print(type(MyClass))  # <class 'type'>
print(type(type))     # <class 'type'>
```

Встроенный `type` — это метакласс по умолчанию для всех классов в Python. Когда интерпретатор встречает определение класса, он вызывает `type` для его создания.

## Как работает type

`type` можно вызвать двумя способами.

Одноаргументная форма возвращает тип объекта:

```python
type(42)       # <class 'int'>
type("hello")  # <class 'str'>
```

Трёхаргументная форма создаёт новый класс динамически:

```python
# type(name, bases, namespace)
MyClass = type("MyClass", (object,), {"x": 10, "greet": lambda self: "hello"})

obj = MyClass()
print(obj.x)        # 10
print(obj.greet())  # hello
```

Это полный эквивалент следующего определения:

```python
class MyClass:
    x = 10

    def greet(self):
        return "hello"
```

Когда Python обрабатывает блок `class`, он по сути выполняет тело класса как функцию, собирает получившийся словарь атрибутов и передаёт его в `type(name, bases, namespace)`.

## Создание собственного метакласса

Собственный метакласс создаётся наследованием от `type`. Два ключевых метода, которые можно переопределить:

- `__new__` — вызывается при создании самого класса (до его инициализации);
- `__init__` — вызывается после того, как класс уже создан.

```python
class LoggingMeta(type):
    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, namespace)
        print(f"Создан класс: {name}")
        return cls

    def __init__(cls, name, bases, namespace):
        super().__init__(name, bases, namespace)
        print(f"Инициализирован класс: {name}")


class Animal(metaclass=LoggingMeta):
    pass

# При импорте модуля выведет:
# Создан класс: Animal
# Инициализирован класс: Animal
```

Метакласс указывается через именованный аргумент `metaclass` в сигнатуре класса. Все подклассы унаследуют этот метакласс автоматически:

```python
class Dog(Animal):  # LoggingMeta сработает снова
    pass
# Создан класс: Dog
# Инициализирован класс: Dog
```

## Метод __prepare__

Метод `__prepare__` вызывается до исполнения тела класса и возвращает словарь (или объект, похожий на словарь), в который будут записываться атрибуты. Это позволяет контролировать порядок объявления атрибутов или подменить сам словарь.

```python
from collections import OrderedDict

class OrderedMeta(type):
    @classmethod
    def __prepare__(mcs, name, bases):
        return OrderedDict()

    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, dict(namespace))
        cls._field_order = list(namespace.keys())
        return cls


class Point(metaclass=OrderedMeta):
    x = 0
    y = 0
    z = 0

print(Point._field_order)  # ['__module__', '__qualname__', 'x', 'y', 'z']
```

Начиная с Python 3.7, обычные словари сохраняют порядок вставки, поэтому `OrderedDict` здесь менее актуален, но паттерн остаётся полезным для более сложных структур.

## Практические примеры

### Паттерн Singleton

Метакласс — один из самых чистых способов реализовать синглтон без декораторов и скрытых переменных:

```python
class SingletonMeta(type):
    _instances: dict = {}

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]


class Database(metaclass=SingletonMeta):
    def __init__(self, url: str):
        self.url = url


db1 = Database("postgresql://localhost/mydb")
db2 = Database("postgresql://localhost/other")

print(db1 is db2)   # True
print(db1.url)      # postgresql://localhost/mydb
```

Переопределение `__call__` на метаклассе перехватывает вызов `Database(...)` до того, как будет создан новый экземпляр.

### Реестр подклассов

Метакласс может автоматически регистрировать каждый подкласс в словаре — полезно для плагинных систем и сериализаторов:

```python
class PluginMeta(type):
    registry: dict = {}

    def __init__(cls, name, bases, namespace):
        super().__init__(name, bases, namespace)
        if bases:  # пропускаем базовый класс
            PluginMeta.registry[name] = cls


class BasePlugin(metaclass=PluginMeta):
    def run(self):
        raise NotImplementedError


class CSVPlugin(BasePlugin):
    def run(self):
        return "Обработка CSV"


class JSONPlugin(BasePlugin):
    def run(self):
        return "Обработка JSON"


print(PluginMeta.registry)
# {'CSVPlugin': <class '__main__.CSVPlugin'>, 'JSONPlugin': <class '__main__.JSONPlugin'>}

plugin = PluginMeta.registry["CSVPlugin"]()
print(plugin.run())  # Обработка CSV
```

### Валидация атрибутов при определении класса

Метакласс позволяет проверить структуру класса на этапе его объявления, а не в момент создания экземпляра:

```python
class StrictModelMeta(type):
    def __new__(mcs, name, bases, namespace):
        annotations = namespace.get("__annotations__", {})
        required = namespace.get("__required_fields__", [])

        missing = [field for field in required if field not in annotations]
        if missing:
            raise TypeError(
                f"Класс {name} обязан объявить аннотации для: {missing}"
            )

        return super().__new__(mcs, name, bases, namespace)


class StrictModel(metaclass=StrictModelMeta):
    pass


class User(StrictModel):
    __required_fields__ = ["name", "email"]
    name: str
    email: str
    # Если убрать одну аннотацию — TypeError при импорте
```

### Автоматическое добавление методов

Метакласс может обогащать класс дополнительными методами на основе его атрибутов — так устроены многие ORM:

```python
class AutoPropertyMeta(type):
    def __new__(mcs, name, bases, namespace):
        annotations = namespace.get("__annotations__", {})
        for field_name in annotations:
            private = f"_{field_name}"

            def make_property(attr):
                private_attr = f"_{attr}"

                def getter(self):
                    return getattr(self, private_attr, None)

                def setter(self, value):
                    setattr(self, private_attr, value)

                return property(getter, setter)

            namespace[field_name] = make_property(field_name)

        return super().__new__(mcs, name, bases, namespace)


class Config(metaclass=AutoPropertyMeta):
    host: str
    port: int

    def __init__(self, host: str, port: int):
        self.host = host
        self.port = port


cfg = Config("localhost", 8080)
print(cfg.host)  # localhost
cfg.port = 9090
print(cfg.port)  # 9090
```

## Метаклассы и наследование

Если в иерархии классов появляются несколько метаклассов, Python требует, чтобы один из них был подклассом всех остальных. Иначе возникает ошибка `TypeError: metaclass conflict`:

```python
class MetaA(type):
    pass

class MetaB(type):
    pass

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

# class C(A, B): pass  # TypeError: metaclass conflict

# Решение — создать объединяющий метакласс
class MetaC(MetaA, MetaB):
    pass

class C(A, B, metaclass=MetaC):
    pass
```

## __init_subclass__ как альтернатива

По большей части задачи, решаемые метаклассами, можно решить проще через `__init_subclass__` — хук, добавленный в Python 3.6. Он вызывается при создании каждого подкласса и не требует написания метакласса:

```python
class PluginBase:
    _plugins: dict = {}

    def __init_subclass__(cls, plugin_name: str = "", **kwargs):
        super().__init_subclass__(**kwargs)
        if plugin_name:
            PluginBase._plugins[plugin_name] = cls


class XMLPlugin(PluginBase, plugin_name="xml"):
    def process(self):
        return "XML processing"


class YAMLPlugin(PluginBase, plugin_name="yaml"):
    def process(self):
        return "YAML processing"


print(PluginBase._plugins)
# {'xml': <class 'XMLPlugin'>, 'yaml': <class 'YAMLPlugin'>}
```

Это более читаемо и менее сложно — рекомендуйте `__init_subclass__` как первый инструмент, и берите метакласс только когда нужен полный контроль над созданием класса (например, `__prepare__` или перехват `__call__`).

## Когда использовать метаклассы

Метакласс — мощный, но тяжёлый инструмент. Его стоит применять, когда:

- нужен полный контроль над процессом создания класса (`__new__`, `__prepare__`);
- необходимо перехватить инстанцирование через `__call__` (Singleton, пул объектов);
- вы пишете фреймворк или библиотеку, где конечный пользователь определяет подклассы и ожидает автоматического поведения;
- `__init_subclass__` и дескрипторы недостаточны для задачи.

Для большинства прикладного кода достаточно `__init_subclass__`, дескрипторов или декораторов классов. Код с метаклассами сложнее отлаживать и читать, поэтому добавляйте их только когда альтернативы действительно не подходят.

## Итог

Метаклассы открывают доступ к механизму создания классов в Python. Понимание `type` как метакласса по умолчанию, методов `__new__`, `__init__`, `__prepare__` и `__call__` позволяет строить мощные абстракции: реестры плагинов, синглтоны, системы валидации схем и ORM-подобные инструменты. При этом важно помнить: метакласс — это последний рубеж, а не первый выбор.

Чтобы глубже разобраться с ООП в Python и другими продвинутыми паттернами, смотрите курс [Python на PurpleSchool](https://purpleschool.ru/course/python?utm_source=knowledgebase&utm_medium=text&utm_campaign=python-metaclasses).