---
metaTitle: Процессы и их просмотр в Docker
metaDescription: Узнайте о том, как управлять и просматривать процессы в Docker. Освойте команды, которые помогут вам управлять контейнерами и следить за выполнением процессов.
author: Олег Марков
title: Процессы и их просмотр в Docker
preview: Изучите, как Docker позволяет управлять процессами. Узнайте, какие команды использовать для контроля за контейнерами и выполнения процессов. Примеры и пояснения помогут вам уверенно работать с Docker.
---

## Как посмотреть контейнеры в Docker

Посмотреть запущенные контейнеры — `docker ps`:

```bash
docker ps
# Показывает: ID, образ, команда, время запуска, статус, порты, имя
```

**Посмотреть все контейнеры** (включая остановленные):
```bash
docker ps -a
# Показывает все контейнеры, даже те, что сейчас не работают
```

**Посмотреть процессы внутри контейнера:**
```bash
docker top <container_id>
# Или docker exec -it <container_id> ps aux
```

**Статистика в реальном времени** (CPU, память, сеть):
```bash
docker stats
# Как htop, но для Docker-контейнеров
```

**Основные команды Docker:**
- `docker ps` — список запущенных контейнеров
- `docker ps -a` — все контейнеры
- `docker top <id>` — процессы внутри контейнера
- `docker stats` — мониторинг ресурсов
- `docker logs <id>` — логи контейнера

## Основные команды Docker для работы с контейнерами

### Как посмотреть запущенные контейнеры Docker

Просмотр запущенных контейнеров — `docker ps`:

```bash
docker ps
# CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

Колонки вывода:
- `CONTAINER ID` — короткий ID контейнера
- `IMAGE` — образ, из которого создан контейнер
- `COMMAND` — команда, запущенная в контейнере
- `CREATED` — когда создан
- `STATUS` — статус (Up 2 hours, Exited)
- `PORTS` — проброшенные порты
- `NAMES` — имя контейнера

### Как посмотреть все контейнеры Docker

Включая остановленные:

```bash
docker ps -a
# Покажет все контейнеры: запущенные, остановленные, завершённые
```

Альтернатива (Docker 1.13+):
```bash
docker container ls -a
# Та же команда, новый синтаксис
```

### Как посмотреть список образов Docker

```bash
docker images
# Или: docker image ls
```

## Просмотр процессов внутри контейнера

### docker top — процессы контейнера

Быстрый способ увидеть процессы без входа в контейнер:

```bash
docker top <container_id>
# UID   PID   PPID   C   STIME   TTY   TIME      CMD
# root  1234  5678   0   10:00   ?     00:00:01  nginx
```

### docker exec — детальный просмотр

Запустить `ps` или `top` внутри контейнера:

```bash
docker exec <container_id> ps aux
# Покажет все процессы внутри контейнера

docker exec -it <container_id> top
# Интерактивный top (выход: q)
```

В минимальных образах (Alpine, nginx) команд `ps` и `top` часто нет — нужен пакет `procps`. Интерактивный `top` требует флаг `-it`.

## Мониторинг ресурсов контейнеров

### docker stats — реальное время

Статистика CPU, памяти, сети и диска:

```bash
docker stats
# Обновляется в реальном времени, как htop
```

Вывод:
```
CONTAINER ID   NAME      CPU %   MEM USAGE / LIMIT   MEM %   NET I/O       BLOCK I/O
abc123         web       0.5%    128MB / 2GB         6.4%    1.2MB / 800KB 0B / 0B
```

Статистика конкретного контейнера:
```bash
docker stats <container_id>
```

## Частые ошибки при работе с контейнерами

### Ошибка: `Error: No such container`

**Текст ошибки:**
```bash
docker top abc123
Error: No such container: abc123
```

**Причина:** контейнер с таким ID не существует или уже удалён.

**Решение:**
```bash
# Проверить список всех контейнеров
docker ps -a
# Или найти по имени
docker ps -a | grep имя
```

### Ошибка: `Cannot connect to the Docker daemon`

**Текст ошибки:**
```bash
docker ps
Cannot connect to the Docker daemon at unix:///var/run/docker.sock
Is the docker daemon running?
```

**Причина:** Docker не запущен или у пользователя нет прав.

**Решение:**
```bash
# Запустить Docker
sudo systemctl start docker
# Или добавить пользователя в группу docker
sudo usermod -aG docker $USER
# Перелогиниться для применения
```

### Ошибка: контейнер сразу завершается

**Проблема:** `docker run` создаёт контейнер, но он сразу останавливается.

**Причина:** контейнер завершает основной процесс и выходит.

**Решение:**
```bash
# Посмотреть логи завершённого контейнера
docker logs <container_id>

# Запустить в интерактивном режиме
docker run -it <image> /bin/bash
# В Alpine и многих минимальных образах bash нет — используйте /bin/sh
```

## Сравнение команд просмотра контейнеров

| Команда | Что показывает | Когда использовать |
|---------|---------------|-------------------|
| `docker ps` | Только запущенные контейнеры | Быстрая проверка активных |
| `docker ps -a` | Все контейнеры | Поиск остановленных |
| `docker container ls` | То же, что `docker ps` | Новый синтаксис (1.13+) |
| `docker top <id>` | Процессы внутри контейнера | Быстрый просмотр без входа |
| `docker stats` | Мониторинг ресурсов в реальном времени | Отладка нагрузки |
| `docker logs <id>` | Вывод логов контейнера | Поиск ошибок |

## Заключение

Просмотр контейнеров в Docker: `docker ps` (запущенные), `docker ps -a` (все), `docker top <id>` (процессы), `docker stats` (мониторинг). Для детального просмотра — `docker exec <id> ps aux`. Частые проблемы: «No such container» (проверьте `docker ps -a`), «Cannot connect to daemon» (запустите Docker или добавьте пользователя в группу docker).

**Дополнительные материалы:**
- [Официальная документация Docker — docker ps](https://docs.docker.com/reference/cli/docker/container/ls/)
- [Официальная документация Docker — docker stats](https://docs.docker.com/reference/cli/docker/container/stats/)
- [Официальная документация Docker — docker top](https://docs.docker.com/reference/cli/docker/container/top/)
