# Лабораторная работа №3: Docker Compose

## Что сделано
Собрал через Docker Compose связку из двух копий бэкенда на Flask (`backend-1`, `backend-2`) и балансировщика `nginx`.

* В `app.py` добавил вывод `SERVICE_NAME` в JSON (чтобы видеть, какая реплика ответила) и маршрут `/health`.
* В оба бэкенда примонтировал общую папку `./data:/data` для хранения файла счётчика.
* Настроил `healthcheck` (через `urllib` в Python) и `depends_on: service_healthy`, чтобы Nginx стартовал только после готовности бэкендов.
* В `nginx.conf` настроил проксирование с 80-го порта на `backend-1:8000` и `backend-2:8000` по очереди.
* Рабочий `.env` добавил в `.gitignore`, в репозитории оставил пустой `.env.example`.

## Запуск

Создать `.env`:
```env
PORT=8000
DATA_FILE=/data/counter.txt
SERVICE_NAME=backend
```

Запустить и остановить:
```bash
docker compose up -d --build
docker compose down
```

## Проверка работы

### 1. Обычная работа (балансировка и общий счётчик)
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

### 2. Остановка `backend-1`
```bash
\$ docker compose stop backend-1
[+] Stopping 1/1
 ✔ Container docker_lab3-backend-1-1  Stopped

\$ curl -s http://localhost/inc
{"container":"87a22024857a","counter":5,"data_file":"/data/counter.txt","service":"backend-2"}

\$ curl -s http://localhost/inc
{"container":"87a22024857a","counter":6,"data_file":"/data/counter.txt","service":"backend-2"}
```

### 3. Повторный запуск `backend-1`
```bash
\$ docker compose start backend-1
[+] Starting 1/1
 ✔ Container docker_lab3-backend-1-1  Started

\$ curl -s http://localhost/inc
{"container":"4e2bdc8bee76","counter":11,"data_file":"/data/counter.txt","service":"backend-1"}

\$ curl -s http://localhost/inc
{"container":"87a22024857a","counter":12,"data_file":"/data/counter.txt","service":"backend-2"}
```

## Вопросы

1. **Что будет, если остановить `backend-1`?**  
   Сервис продолжит работать. Nginx временно исключит `backend-1` (на 10 секунд по умолчанию) и отправит все запросы на `backend-2`.

2. **Что будет, если запустить `backend-1` обратно?**  
   Когда пройдёт тайм-аут `fail_timeout` (10 секунд), Nginx снова начнёт чередовать оба сервера. Данные не пропадут, потому что оба берут их из общей папки `./data`.

3. **Где остаётся единая точка отказа?**  
   * **Nginx** — он один; если упадёт, доступ снаружи пропадёт.
   * **Файл `./data/counter.txt`** — при одновременных запросах оба бэкенда могут перезаписать данные друг друга (нужна нормальная БД вместо файла).
