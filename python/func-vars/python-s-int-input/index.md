---
metaTitle: "int(input()) в Python: как ввести и обработать число"
metaDescription: "Как получить число от пользователя в Python: input(), преобразование через int и float, проверка ввода и типичные ошибки ValueError. С примерами кода."
author: Олег Марков
title: Обработка чисел, введённых через input в Python
preview: Разбираем, как работать с числами, введёнными через input в Python, и преобразовывать их для дальнейших вычислений.
---

## Что такое int(input()) в Python

`int(input())` — преобразует ввод пользователя из строки в целое число:

```python
age = int(input("Введите возраст: "))
print("Через год вам будет", age + 1)
```

**Почему нужно int():**
`input()` всегда возвращает **строку**, даже если вы ввели число. Без `int()` нельзя выполнять математические операции:

```python
# Без int — ошибка:
age = input("Возраст: ")  # age = "25" (строка)
print(age + 1)  # TypeError: can only concatenate str to str

# С int — правильно:
age = int(input("Возраст: "))  # age = 25 (число)
print(age + 1)  # 26
```

**Для дробных чисел** используйте `float()`:
```python
price = float(input("Цена: "))  # 19.99
```

### Считывание чисел с плавающей точкой

```python
num = float(input("Введите число с плавающей точкой: "))
print(f"Квадрат числа: {num ** 2}")
```

`float()` позволяет работать с дробными числами и выполнять вычисления с плавающей точкой.

При работе с числовым вводом важно учитывать проверку корректности данных. Для системного освоения работы с вводом и типами данных в Python стоит пройти курс [Основы Python](https://purpleschool.ru/course/python-basics?utm_source=knowledgebase&utm_medium=article&utm_campaign=Obrabotka_chisel_vvedyonnyh_cherez_input_v_Python).
На курсе 209 уроков, 34 упражнения, AI-тренажёры для практики 24/7, решение задач с живым ревью наставника и еженедельные встречи с менторами.

## Частые ошибки с int(input())

### Ошибка: `ValueError: invalid literal for int() with base 10`

**Текст ошибки:**
```python
age = int(input("Возраст: "))
# Пользователь вводит: abc
# ValueError: invalid literal for int() with base 10: 'abc'
```

**Причина:** пользователь ввёл не число или пустую строку.

**Решение — обработка ошибки:**
```python
try:
    age = int(input("Введите возраст: "))
    print(f"Вам {age} лет")
except ValueError:
    print("Ошибка: введите целое число")
```

### Ошибка: попытка сложить строку с числом

**Проблема:**
```python
age = input("Возраст: ")  # age = "25" (строка!)
print("Через год:", age + 1)
# TypeError: can only concatenate str (not "int") to str
```

**Решение:** преобразовать в int:
```python
age = int(input("Возраст: "))
print("Через год:", age + 1)  # 26
```

### Ошибка: float вместо int

**Проблема:** пользователь ввёл дробное число:
```python
count = int(input("Количество: "))
# Ввод: 5.5
# ValueError: invalid literal for int() with base 10: '5.5'
```

**Решение:** использовать `float()` или преобразовать:
```python
count = int(float(input("Количество: ")))
# 5.5 → 5.0 → 5
```

## Как ввести несколько чисел за один раз

### Несколько чисел через пробел

```python
# Ввод: 5 10 15
numbers = input("Введите числа через пробел: ").split()
numbers = [int(num) for num in numbers]
print(numbers)  # [5, 10, 15]
```

**С обработкой ошибок:**
```python
try:
    numbers = [int(x) for x in input("Числа: ").split()]
    print("Сумма:", sum(numbers))
except ValueError:
    print("Одно из значений не является числом")
```

### Несколько чисел построчно

```python
print("Введите 3 числа:")
a = int(input("Первое: "))
b = int(input("Второе: "))
c = int(input("Третье: "))
print("Сумма:", a + b + c)
```

### Частозадаваемые вопросы

**Почему результат input всегда строка?**
`input()` возвращает данные как строку, независимо от введённого значения.

**Как избежать ошибок при вводе числа?**
Использовать `try-except` или проверку с `isdigit()` для целых чисел.

**Можно ли вводить несколько чисел за один раз?**
Да, через пробел и метод `split()`, затем преобразовать их в нужный тип.

**Что делать, если нужно дробное число?**
Использовать `float()` для преобразования строки в число с плавающей точкой.

## Сравнение способов ввода

| Способ | Тип результата | Когда использовать |
|--------|---------------|-------------------|
| `input()` | Строка | Текстовый ввод |
| `int(input())` | Целое число | Вычисления с целыми |
| `float(input())` | Дробное число | Вычисления с дробными |
| `input().split()` | Список строк | Несколько значений через пробел |
| `[int(x) for x in input().split()]` | Список целых | Несколько чисел через пробел |

## Заключение

`int(input())` преобразует ввод пользователя из строки в целое число. Без `int()` нельзя выполнять математические операции (TypeError). Частая ошибка: `ValueError: invalid literal for int()` — пользователь ввёл не число. Решение: обработка `try/except`. Для дробных — `float(input())`. Для нескольких чисел через пробел: `[int(x) for x in input().split()]`.

**Дополнительные материалы:**
- [Официальная документация Python — input()](https://docs.python.org/3/builtins/functions.html#input)
- [Официальная документация Python — int()](https://docs.python.org/3/builtins/functions.html#int)
- [Программа на Python](/knowledge-base/python/osnovy/python-programma)
- [Округление чисел](/knowledge-base/python/data/okruglenie-chisel-v-python)
