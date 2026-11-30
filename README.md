# Лабораторная работа №3: Docker Compose и балансировка нагрузки

**Выполнил:** Морозов Андрей  
**Группа:** М8О-103БВ-26

---

## 1. Цель работы
Освоить оркестрацию многоконтейнерных приложений с помощью **Docker Compose**: развернуть отказоустойчивую связку из нескольких реплик HTTP-сервиса (`backend-1`, `backend-2`), настроить балансировщик нагрузки **Nginx** (алгоритм *Round Robin*), организовать общее хранилище данных на хосте и настроить контроль готовности сервисов через `healthcheck`.

---

## 2. Структура проекта

```text
docker_lab3/
├── app.py              # HTTP-сервис на Flask с поддержкой SERVICE_NAME и эндпоинта /health
├── requirements.txt    # Зафиксированные зависимости с точными версиями
├── Dockerfile          # Многоэтапная (multi-stage) сборка облегчённого образа
├── .dockerignore       # Исключения для контекста сборки образа
├── nginx.conf          # Конфигурация балансировщика нагрузки Nginx (upstream backend_pool)
├── docker-compose.yml  # Описание сервисов, сетей, томов и зависимостей запуска
├── .env                # Локальные переменные окружения (исключён из Git)
├── .env.example        # Шаблон переменных окружения с пустыми значениями
├── .gitignore          # Список файлов и папок, игнорируемых системой контроля версий
├── data/               # Общая директория на хосте для хранения counter.txt (исключена из Git)
└── README.md           # Отчёт о выполнении лабораторной работы
```

---

## 3. Описание ключевых решений

* **Идентификация реплик (`SERVICE_NAME`):** В приложение `app.py` добавлено чтение переменной окружения `SERVICE_NAME`. Каждый эндпоинт (`/inc`, `/view`) возвращает её значение в поле `"service"` JSON-ответа, что позволяет наглядно отслеживать, какая именно реплика (`backend-1` или `backend-2`) обработала конкретный запрос.
* **Проверка готовности (`healthcheck` и `depends_on`):** В сервис добавлен маршрут `/health`, возвращающий `{"status": "ok"}` со статусом `200`. В `docker-compose.yml` для обоих бэкендов настроен `healthcheck` с использованием встроенного в Python модуля `urllib.request` (без утяжеления образа установкой `curl`). Контейнер `nginx` запускается только после перехода обеих реплик в состояние `healthy` (`condition: service_healthy`), что исключает ошибки `502 Bad Gateway` на старте.
* **Балансировка нагрузки (Nginx):** В `nginx.conf` описан блок `upstream backend_pool`, объединяющий `backend-1:8000` и `backend-2:8000`. По умолчанию Nginx распределяет входящие HTTP-запросы с 80-го порта между ними по алгоритму **Round Robin** (по очереди). Внутренние порты бэкендов не пробрасываются на хост — доступ возможен только через балансировщик.
* **Общее состояние через bind mount:** Директория `./data` на хостовой машине монтируется в `/data` обоих контейнеров (`./data:/data`). Благодаря этому обе реплики обращаются к одному и тому же файлу `/data/counter.txt` и поддерживают сквозную нумерацию счётчика.
* **Безопасность конфигурации:** Рабочий файл `.env` и папка с данными `data/` добавлены в `.gitignore`, а в репозиторий помещён шаблон `.env.example` с пустыми значениями переменных.

---

## 4. Инструкция по запуску и проверке

1. **Подготовка окружения:**
   ```bash
   cp .env.example .env
   # Заполнить значения: PORT=8000, DATA_FILE=/data/counter.txt, SERVICE_NAME=backend
   ```

2. **Сборка образов и запуск всех сервисов в фоновом режиме:**
   ```bash
   docker compose up -d --build
   ```

3. **Проверка балансировки нагрузки (Round Robin) и общего файла:**
   ```bash
   curl -s http://localhost/inc
   curl -s http://localhost/inc
   curl -s http://localhost/inc
   curl -s http://localhost/inc
   cat ./data/counter.txt
   ```

4. **Проверка отказоустойчивости (остановка и перезапуск `backend-1`):**
   ```bash
   docker compose stop backend-1
   curl -s http://localhost/inc
   curl -s http://localhost/inc

   docker compose start backend-1
   # После истечения fail_timeout (10 сек) балансировка восстанавливается:
   docker compose ps
   curl -s http://localhost/inc
   curl -s http://localhost/inc
   ```

5. **Остановка и очистка стенда:**
   ```bash
   docker compose down
   ```

---

## 5. Логи успешного прогона сценариев

### Сценарий 1: Балансировка нагрузки (Round Robin) и общий файл данных

**Выполненные команды:**
```bash
curl -s http://localhost/inc
curl -s http://localhost/inc
curl -s http://localhost/inc
curl -s http://localhost/inc
cat ./data/counter.txt
```

**Фактический вывод:**
```text
{"container":"4e2bdc8bee76","counter":1,"data_file":"/data/counter.txt","service":"backend-1"}
{"container":"87a22024857a","counter":2,"data_file":"/data/counter.txt","service":"backend-2"}
{"container":"4e2bdc8bee76","counter":3,"data_file":"/data/counter.txt","service":"backend-1"}
{"container":"87a22024857a","counter":4,"data_file":"/data/counter.txt","service":"backend-2"}
4
```
*Вывод:* Запросы строго чередуются между `backend-1` (`4e2bdc8bee76`) и `backend-2` (`87a22024857a`), а счётчик последовательно растёт до `4` в общем файле `./data/counter.txt`.

---

### Сценарий 2: Остановка одной из реплик (`backend-1`)

**Выполненные команды:**
```bash
docker compose stop backend-1
curl -s http://localhost/inc
curl -s http://localhost/inc
```

**Фактический вывод:**
```text
[+] stop 1/1
 ✔ Container docker_lab3-backend-1-1 Stopped                                3.1s
{"container":"87a22024857a","counter":5,"data_file":"/data/counter.txt","service":"backend-2"}
{"container":"87a22024857a","counter":6,"data_file":"/data/counter.txt","service":"backend-2"}
```
*Вывод:* После остановки `backend-1` сервис сохранил работоспособность без единой ошибки — весь трафик автоматически переключился на оставшийся `backend-2`.

---

### Сценарий 3: Возвращение реплики `backend-1` в строй

**Выполненные команды:**
```bash
docker compose start backend-1
docker compose ps
curl -s http://localhost/inc
curl -s http://localhost/inc
```

**Фактический вывод:**
```text
[+] start 1/1
 ✔ Container docker_lab3-backend-1-1 Started                                0.1s

NAME                     IMAGE                  COMMAND           SERVICE     CREATED          STATUS
docker_lab3-backend-1-1  docker_lab3-backend-1  "python app.py"   backend-1   34 minutes ago   Up 2 minutes (healthy)
docker_lab3-backend-2-1  docker_lab3-backend-2  "python app.py"   backend-2   34 minutes ago   Up 34 minutes (healthy)
docker_lab3-nginx-1      nginx:alpine           "/docker-entrypoint.…" nginx  34 minutes ago   Up 34 minutes

{"container":"4e2bdc8bee76","counter":11,"data_file":"/data/counter.txt","service":"backend-1"}
{"container":"87a22024857a","counter":12,"data_file":"/data/counter.txt","service":"backend-2"}
```
*Вывод:* После запуска `backend-1` прошёл `healthcheck` (`healthy`) и по истечении тайм-аута `fail_timeout` (10 с) в Nginx снова включился в равномерную балансировку запросов с актуальным значением счётчика.

---

## 6. Ответы на контрольные вопросы (блок «Подумать»)

1. **Что произойдёт, если остановить контейнер `backend-1`? Как поведут себя запросы?**
   Система продолжит штатно обслуживать запросы без сбоев. При первом обращении к недоступному `backend-1` балансировщик Nginx фиксирует ошибку соединения, временно помечает сервер как неактивный (на время `fail_timeout`, по умолчанию 10 секунд) и перенаправляет запрос на живой экземпляр `backend-2`. Счётчик продолжает корректно увеличиваться.

2. **Что произойдёт при повторном запуске `backend-1`?**
   После старта контейнера и истечения тайм-аута `fail_timeout` Nginx автоматически возвращает `backend-1` в пул балансировки Round Robin. Так как оба контейнера подключены к общему каталогу `./data:/data`, `backend-1` сразу считывает актуальное число из общего файла без рассинхронизации.

3. **Где в данной архитектуре остаётся единая точка отказа (Single Point of Failure)?**
   Несмотря на резервирование бэкендов, в системе остаются два уязвимых узла в единственном экземпляре:
   * **Балансировщик Nginx:** при остановке или сбое контейнера `nginx` сервис становится полностью недоступным для внешних клиентов.
   * **Общий текстовый файл на диске (`./data/counter.txt`):** выход из строя диска приведёт к потере данных, а при высокой конкурентной нагрузке одновременная запись из двух процессов без блокировок может вызвать состояние гонки (*race condition*) и потерю инкрементов (в продакшен-системах для этого используют СУБД с транзакциями, например PostgreSQL или Redis).

---

## 7. Вывод
В ходе лабораторной работы была спроектирована и запущена многоконтейнерная архитектура на базе Docker Compose с балансировкой нагрузки через Nginx и общим хранилищем данных. На практике проверена отказоустойчивость при остановке одной из реплик бэкенда, работа механизма `healthcheck` при запуске сервисов и автоматическое восстановление балансировки Round Robin после перезапуска контейнера.
