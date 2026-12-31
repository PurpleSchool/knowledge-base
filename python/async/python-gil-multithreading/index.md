---
metaTitle: "Python GIL: что это и как влияет на многопоточность"
metaDescription: "Разбираем Python GIL — что такое Global Interpreter Lock, почему он существует и как обойти его ограничения в многопоточных приложениях."
author: "Антон Ларичев"
title: "Python GIL и его влияние на многопоточность"
preview: "Узнайте, что такое GIL в Python, почему он ограничивает многопоточность и какие инструменты позволяют писать действительно параллельный код."
---

## Что такое GIL

GIL (Global Interpreter Lock) — это мьютекс, встроенный в CPython (эталонную реализацию Python), который разрешает только одному потоку исполнять байт-код интерпретатора в каждый момент времени. Несмотря на то что операционная система может создавать несколько потоков, реально выполняться будет лишь один из них.

Технически GIL — это блокировка на уровне объекта `PyInterpreterState`. Поток, желающий исполнять Python-код, обязан захватить эту блокировку. Если блокировка занята, поток ждёт.

## Почему GIL вообще существует

GIL появился в CPython по двум причинам:

**Управление памятью через подсчёт ссылок.** CPython отслеживает количество ссылок на каждый объект. Когда счётчик достигает нуля, объект уничтожается. Без глобальной блокировки одновременное изменение счётчика несколькими потоками привело бы к состояниям гонки и утечкам памяти.

**Упрощение интеграции с C-расширениями.** Огромная часть экосистемы Python — это расширения на C (NumPy, lxml и др.). GIL позволяет писать такие расширения без сложной синхронизации внутри них.

Удалить GIL без полной переработки рантайма крайне сложно — это обсуждается с конца 1990-х. В Python 3.13 появился экспериментальный режим `--disable-gil` (PEP 703), но он ещё не стал стандартным.

## Как GIL проявляется на практике

Рассмотрим простой пример: два потока суммируют числа.

```python
import threading
import time

def count_up(n):
    total = 0
    for i in range(n):
        total += i
    return total

def run_sequential(n):
    start = time.perf_counter()
    count_up(n)
    count_up(n)
    return time.perf_counter() - start

def run_threaded(n):
    start = time.perf_counter()
    t1 = threading.Thread(target=count_up, args=(n,))
    t2 = threading.Thread(target=count_up, args=(n,))
    t1.start()
    t2.start()
    t1.join()
    t2.join()
    return time.perf_counter() - start

N = 10_000_000
seq_time = run_sequential(N)
thr_time = run_threaded(N)

print(f"Последовательно: {seq_time:.2f}с")
print(f"Два потока:      {thr_time:.2f}с")
```

Вывод будет примерно таким:

```
Последовательно: 1.20с
Два потока:      1.35с
```

Два потока работают **медленнее**, чем последовательный код. Причина — накладные расходы на переключение контекста и конкуренцию за GIL.

## CPU-bound vs I/O-bound задачи

GIL по-разному влияет на разные типы задач — это ключевое понимание для правильного выбора инструментов.

### CPU-bound (вычислительные задачи)

Задачи, которые постоянно нагружают процессор: математические вычисления, сжатие данных, обработка изображений. Здесь потоки Python **не дают прироста производительности** — все они выстраиваются в очередь за GIL.

```python
import threading
import math

def cpu_heavy(n):
    # Задача полностью на CPU
    return sum(math.sqrt(i) for i in range(n))

# Запуск в 4 потоках не ускорит выполнение
threads = [threading.Thread(target=cpu_heavy, args=(5_000_000,)) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()
```

### I/O-bound (задачи ввода-вывода)

Задачи, которые ждут внешних ресурсов: HTTP-запросы, работа с базой данных, чтение файлов. Во время ожидания поток **освобождает GIL**, давая другим потокам работать.

```python
import threading
import urllib.request
import time

URLs = [
    "https://httpbin.org/delay/1",
    "https://httpbin.org/delay/1",
    "https://httpbin.org/delay/1",
]

def fetch(url):
    with urllib.request.urlopen(url) as r:
        return r.read()

# Последовательно — около 3 секунд
start = time.perf_counter()
for url in URLs:
    fetch(url)
print(f"Последовательно: {time.perf_counter() - start:.1f}с")

# В потоках — около 1 секунды (потоки ждут ответа параллельно)
start = time.perf_counter()
threads = [threading.Thread(target=fetch, args=(url,)) for url in URLs]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(f"В потоках: {time.perf_counter() - start:.1f}с")
```

Для I/O-bound задач потоки Python эффективны, несмотря на GIL.

## Механизм переключения GIL

GIL не удерживается бесконечно. Интерпретатор принудительно освобождает его по одному из двух условий:

1. **По таймауту.** Раз в `sys.getswitchinterval()` секунд (по умолчанию 5 мс) интерпретатор проверяет, есть ли другие потоки, ожидающие GIL. Если есть — текущий поток его освобождает.
2. **При системных вызовах.** Любой блокирующий I/O (сеть, диск, `time.sleep`) автоматически освобождает GIL.

```python
import sys

print(sys.getswitchinterval())  # 0.005 (5 мс)

# Можно изменить (не рекомендуется в продакшене)
sys.setswitchinterval(0.001)
```

## Как обойти GIL для CPU-bound задач

### multiprocessing — несколько процессов вместо потоков

Каждый процесс имеет свой интерпретатор и свой GIL. Настоящий параллелизм достигается за счёт разных процессов.

```python
import multiprocessing
import math
import time

def cpu_heavy(n):
    return sum(math.sqrt(i) for i in range(n))

if __name__ == "__main__":
    N = 5_000_000
    CPU_COUNT = multiprocessing.cpu_count()

    # Последовательно
    start = time.perf_counter()
    results = [cpu_heavy(N) for _ in range(CPU_COUNT)]
    print(f"Последовательно: {time.perf_counter() - start:.2f}с")

    # Параллельно через процессы
    start = time.perf_counter()
    with multiprocessing.Pool(processes=CPU_COUNT) as pool:
        results = pool.map(cpu_heavy, [N] * CPU_COUNT)
    print(f"Pool процессов ({CPU_COUNT} ядер): {time.perf_counter() - start:.2f}с")
```

Ограничение `multiprocessing`: данные между процессами передаются через сериализацию (pickle), что добавляет накладные расходы при передаче больших объёмов данных.

### concurrent.futures — удобная обёртка

`ProcessPoolExecutor` из модуля `concurrent.futures` предоставляет более высокоуровневый API.

```python
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
import math
import time

def process_chunk(chunk):
    return sum(math.sqrt(i) for i in chunk)

def split_work(n, workers):
    chunk_size = n // workers
    return [range(i * chunk_size, (i + 1) * chunk_size) for i in range(workers)]

if __name__ == "__main__":
    N = 20_000_000
    WORKERS = 4
    chunks = split_work(N, WORKERS)

    # ThreadPoolExecutor — не поможет для CPU-bound
    start = time.perf_counter()
    with ThreadPoolExecutor(max_workers=WORKERS) as executor:
        results = list(executor.map(process_chunk, chunks))
    print(f"ThreadPool: {time.perf_counter() - start:.2f}с")

    # ProcessPoolExecutor — реальный параллелизм
    start = time.perf_counter()
    with ProcessPoolExecutor(max_workers=WORKERS) as executor:
        results = list(executor.map(process_chunk, chunks))
    print(f"ProcessPool: {time.perf_counter() - start:.2f}с")
```

### NumPy и C-расширения

Библиотеки вроде NumPy выполняют тяжёлые вычисления внутри C-кода и явно освобождают GIL на время этих операций.

```python
import numpy as np
import threading
import time

def numpy_work(size):
    arr = np.random.random(size)
    # Вся математика происходит в C, GIL освобождён
    return np.sum(arr ** 2)

size = 10_000_000

# Два потока с NumPy работают быстрее, чем последовательно
start = time.perf_counter()
t1 = threading.Thread(target=numpy_work, args=(size,))
t2 = threading.Thread(target=numpy_work, args=(size,))
t1.start()
t2.start()
t1.join()
t2.join()
print(f"NumPy в потоках: {time.perf_counter() - start:.2f}с")
```

## asyncio как альтернатива для I/O-bound задач

Для I/O-bound задач вместо потоков часто предпочтительнее `asyncio` — один поток, кооперативная многозадачность, никакого GIL.

```python
import asyncio
import aiohttp
import time

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.text()

async def main():
    urls = ["https://httpbin.org/delay/1"] * 5
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
    return results

start = time.perf_counter()
asyncio.run(main())
print(f"asyncio (5 запросов): {time.perf_counter() - start:.1f}с")
# Результат ~1 секунда вместо 5
```

## Когда что использовать

| Тип задачи | Рекомендация |
|---|---|
| I/O-bound, много соединений | `asyncio` + `aiohttp`/`httpx` |
| I/O-bound, простые случаи | `threading` / `ThreadPoolExecutor` |
| CPU-bound, чистый Python | `multiprocessing` / `ProcessPoolExecutor` |
| CPU-bound, числа/массивы | NumPy, SciPy (освобождают GIL) |
| CPU-bound, произвольный код | `multiprocessing` или Cython/Numba |

## Проверка, освобождает ли функция GIL

Если вы пишете C-расширение или используете `ctypes`, можно явно управлять GIL:

```python
import ctypes

# В C-коде эквивалентно:
# Py_BEGIN_ALLOW_THREADS ... Py_END_ALLOW_THREADS

# В Python через ctypes:
lib = ctypes.CDLL(None)  # Загрузка libc

# При вызове ctypes-функций GIL по умолчанию освобождается
# Это позволяет другим потокам работать во время C-вызова
```

Для проверки поведения реальных библиотек удобно использовать `threading` + счётчик:

```python
import threading
import time

counter = 0
running = True

def increment_counter():
    global counter
    while running:
        counter += 1

def target_function():
    # Если GIL освобождается — counter вырастет
    # Если нет — counter почти не изменится
    time.sleep(0.1)  # sleep освобождает GIL

global running
running = True
counter = 0

bg = threading.Thread(target=increment_counter)
bg.start()
target_function()
running = False
bg.join()

print(f"Счётчик вырос на {counter} — GIL освобождался")
```

## Итоги

GIL — это намеренный компромисс в дизайне CPython: простота реализации и безопасность C-расширений в обмен на ограничение истинного параллелизма в потоках.

Практические выводы:

- Для I/O-bound задач потоки Python работают хорошо — GIL освобождается во время ожидания.
- Для CPU-bound задач используйте `multiprocessing` или библиотеки, освобождающие GIL (NumPy).
- `asyncio` — лучший выбор для высоконагруженных I/O-сценариев с множеством одновременных операций.
- Не пытайтесь ускорить вычислительный Python-код простым добавлением потоков.

Понимание GIL помогает правильно выбирать инструменты под задачу и не тратить время на оптимизацию, которая не даст результата.

Чтобы глубже разобраться с асинхронным программированием, многопроцессорностью и написанием эффективного Python-кода, приходите на курс [Python-разработки на PurpleSchool](https://purpleschool.ru/course/python?utm_source=knowledgebase&utm_medium=text&utm_campaign=python-gil-multithreading).