# Лабораторная работа №3: Docker Compose

**Выполнил:** Морозов Андрей  
**Группа:** М8О-103БВ-26

---

## Что сделано

Поднял связку из трёх контейнеров через Docker Compose: два одинаковых бэкенда на Flask (`backend-1` и `backend-2`) и балансировщик нагрузки `nginx` перед ними.

* **Приложение (`app.py`):** взял счётчик из прошлой лабы, добавил вывод переменной `SERVICE_NAME` в JSON (чтобы видеть, какая именно реплика ответила) и эндпоинт `/health` для проверки готовности контейнера.
* **Общие данные:** примонтировал локальную папку `./data` внутрь обоих бэкендов как `/data` — оба читают и пишут в один общий файл `counter.txt`.
* **Запуск и здоровье:** в `docker-compose.yml` настроил `healthcheck` для бэкендов (проверяется встроенным `urllib` в Python, чтобы не ставить `curl` в `slim`-образ). Nginx стартует только после того, как оба бэкенда станут `healthy` (`depends_on: condition: service_healthy`).
* **Балансировка (`nginx.conf`):** Nginx слушает 80-й порт и раскидывает запросы по очереди (`Round Robin`) на `backend-1:8000` и `backend-2:8000`.
* **Окружение:** реальные настройки лежат в `.env` (добавлен в `.gitignore`), в репозитории оставлен пустой шаблон `.env.example`.

---

## Как запускать

1. Создать `.env` по примеру `.env.example`:
   ```env
   PORT=8000
   DATA_FILE=/data/counter.txt
   SERVICE_NAME=backend
   ```
2. Собрать и поднять контейнеры:
   ```bash
   docker compose up -d --build
   ```
3. Проверить запросы:
   ```bash
   curl http://localhost/inc
   curl http://localhost/view
   ```
4. Остановить и убрать контейнеры:
   ```bash
   docker compose down
   ```

---

## Проверка сценариев (логи)

### 1. Балансировка между репликами и общий счётчик

Запросы по очереди уходят на `backend-1` и `backend-2`, счётчик растёт последовательно:

```bash
\$ curl -s http://localhost/inc
{"container":"4e2bdc8bee76","counter":1,"data_file":"/data/counter.txt","service":"backend-1"}

\$ curl -s http://localhost/inc
{"container":"87a22024857a","counter":2,"data_file":"/data/counter.txt","service":"backend-2"}

\$ curl -s http://localhost/inc
{"container":"4e2bdc8bee76","counter":3,"data_file":"/data/counter.txt","service":"backend-1"}

\$ curl -s http://localhost/inc
{"container":"87a22024857a","counter":4,"data_file":"/data/counter.txt","service":"backend-2"}

\$ cat ./data/counter.txt
4
```

### 2. Остановка одной реплики (`backend-1`)

После остановки `backend-1` сервис продолжает работать без ошибок, весь трафик идёт на `backend-2`:

```bash
\$ docker compose stop backend-1
[+] Stopping 1/1
 ✔ Container docker_lab3-backend-1-1  Stopped

\$ curl -s http://localhost/inc
{"container":"87a22024857a","counter":5,"data_file":"/data/counter.txt","service":"backend-2"}

\$ curl -s http://localhost/inc
{"container":"87a22024857a","counter":6,"data_file":"/data/counter.txt","service":"backend-2"}
```

### 3. Обратный запуск `backend-1`

После запуска `backend-1` и истечения тайм-аута проверки в Nginx (`fail_timeout=10s`) балансировка по кругу восстанавливается:

```bash
\$ docker compose start backend-1
[+] Starting 1/1
 ✔ Container docker_lab3-backend-1-1  Started

\$ curl -s http://localhost/inc
{"container":"4e2bdc8bee76","counter":11,"data_file":"/data/counter.txt","service":"backend-1"}

\$ curl -s http://localhost/inc
{"container":"87a22024857a","counter":12,"data_file":"/data/counter.txt","service":"backend-2"}
```

---

## Ответы на вопросы

1. **Что будет, если остановить `backend-1`?**  
   Приложение не упадет. Nginx заметит, что `backend-1` не отвечает, временно уберёт его из пула (на 10 секунд по умолчанию) и отправит все запросы на `backend-2`. Счётчик продолжит нормально расти.

2. **Что будет, если запустить `backend-1` обратно?**  
   Когда пройдёт `fail_timeout` (10 секунд), Nginx снова начнёт слать на него запросы по очереди с `backend-2`. Данные не потеряются, так как оба читают актуальное число из общей папки `./data`.

3. **Где здесь остаётся единая точка отказа?**  
   * **Сам Nginx** — он запущен в одном экземпляре. Если упадёт он, доступ к сервису снаружи пропадёт полностью.
   * **Общий текстовый файл `./data/counter.txt`** — при одновременных запросах к двум репликам возможна гонка записи (race condition), когда оба процесса прочитают одно число и перезапишут друг друга, плюс нет резервирования диска. В реальных проектах вместо файла используют общую БД (например, PostgreSQL или Redis).
