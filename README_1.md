# ДЗ по Docker

Упакуйте готовое веб-приложение со счётчиком в Docker. Код приложения менять запрещено.

## Исходники

В [app](./app) — код приложения, описание его зависимостей и описание работы. Изучите это перед выполнением ДЗ. Репозиторий шаблон доступен по [ссылке](https://github.com/null-ref-exc/hw_3_template/tree/main)

## Оценивание

Максимум — **10 баллов**

Пункты выполняются **строго** последовательно

## 4 балла — один контейнер

Напишите Dockerfile, соберите образ и запустите приложение. Опубликуйте порт, передайте приветствие через переменную окружения, проверьте увеличение счётчика и посмотрите логи.

## 6 баллов — Compose и данные

Настройте запуск через Docker Compose. Сделайте порт и приветствие настраиваемыми, добавьте `.env.example`. Подключите именованный volume и покажите, что счётчик сохраняется после удаления и повторного создания контейнера.

## 8 баллов — отдельное хранилище

В `compose.yaml` должны работать два сервиса: `app` и `redis`.

1. **Подключение.** Для приложения задайте `STORAGE=redis` и `REDIS_URL=redis://redis:6379/0`. Используйте имя сервиса `redis`, а не `localhost` или IP контейнера. На компьютере публикуется только порт приложения.
2. **Данные.** Подключите именованный volume к `/data` сервиса Redis и включите запись данных на диск.
3. **Готовность.** Добавьте healthcheck обоих сервисов.

### Что проверить

- Выполните несколько `POST /increment`, запишите значение `N`. После `docker compose down` и повторного `up -d` запрос `GET /` должен вернуть тот же `N`. Не используйте `down -v` в этом эксперименте: он удаляет данные.
- Выполните `docker compose stop redis`. Приложение продолжает работать: `GET /healthz` возвращает **200**, а `GET /readyz` и `POST /increment` — **503**.
- Выполните `docker compose start redis`, дождитесь готовности. Без ручного перезапуска приложения `GET /` снова возвращает `N`, следующий POST — `N + 1`.

В отчёт добавьте команды и результаты этих проверок.

[ Как проверить готовность сервиса](https://docs.docker.com/compose/how-tos/startup-order/)

## 10 баллов — проверка восстановления

К уровню 8 нужно добавить ограничения процесса и автоматическую проверку восстановления.

### Ограничения приложения

- Процесс `app` работает с **UID, отличным от 0**
- Корневая файловая система `app` доступна только для чтения
- У `app` заданы лимиты: не больше **256 MiB RAM** и **1 ядра CPU**

### Автоматический сценарий

Добавьте `scripts/check.sh`, запускаемый командой  `./scripts/check.sh`. Скрипт без ручных действий:

1. Создаёт отдельный тестовый Compose-проект с пустым хранилищем и дожидается готовности
2. Проверяет исходный счётчик **0**, выполняет `N` запросов `POST /increment` и проверяет результат **N**
3. Пересоздаёт только контейнер приложения и проверяет, что счётчик сохранился
4. Проверяет отключение и повторный запуск Redis по сценарию уровня 8
5. Создаёт согласованную резервную копию во внешний файл. Допустимо штатно остановить приложение и Redis, затем скопировать весь каталог данных Redis с сохранением структуры и прав
6. Удаляет исходный тестовый проект **вместе с volumes** через `down -v`

### Требования к скрипту

- У запросов и ожидания готовности должны быть тайм-ауты
- При ошибке скрипт сообщает этап и возвращает ненулевой код
- Через `trap` он очищает только свои тестовые ресурсы; фиксированные `container_name` и общий volume между проектами использовать нельзя

На компьютере проверяющего требуются только Docker с Compose и curl; дополнительные инструменты можно запускать в контейнерах. Подтвердите **два успешных запуска подряд**, приложив вывод в отчёт.

[Справка о резервном копировании volumes](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes)

## Как сдавать?

Создайте свой репозиторий и выполните всю работу в нем. Если репозиторий приватный - добавьте преподавателей. После сдайте ссылку на него в [гугл-форму](https://forms.gle/GGvhkaSxikbJi44t9). Не забудьте добавить туда

- Исходники
- Dockerfile
- `.dockerignore`
- README с командами запуска и настройками Compose для уровней от 6 баллов
- Любые файлы который вы считаете нужным

Добавьте короткий отчёт о проверках; для 10 баллов — скрипт проверки.
6 уровень:
compose.yaml
name: count-hw3

services:
  app:
    build: .
    ports:
      - "127.0.0.1:${A_PORT}:8000"
    environment:
      GREETING: ${GREETING}
      STORAGE: sqlite
    volumes:
      - counter-data:/data

volumes:
  counter-data:

.env.example
A_PORT=8080
GREETING=Всем привет!

docker compose config
    environment:
      GREETING: Всем привет!
      STORAGE: sqlite
    volumes:
      - type: volume
        source: counter-data
        target: /data
    ports:
      - host_ip: 127.0.0.1
        target: 8000
        published: "8080"
volumes:
  counter-data:
    name: count-hw3_counter-data

docker compose up -d --build
[+] up 4/4
 ✔ Image count-hw3-app           Built                                                                                                       3.8s
 ✔ Volume count-hw3_counter-data Created                                                                                                     0.0s
 ✔ Network count-hw3_default     Created                                                                                                     0.0s
 ✔ Container count-hw3-app-1     Started  

docker compose ps
NAME              IMAGE           COMMAND              SERVICE   CREATED         STATUS         PORTS
count-hw3-app-1   count-hw3-app   "python -u app.py"   app       7 seconds ago   Up 6 seconds   127.0.0.1:8080->8000/tcp

curl http://127.0.0.1:8080/
{"greeting": "Всем привет!", "count": 0, "hostname": "62d10c8e0038", "storage": "sqlite"}%                                                       
admin@MacBook-Pro-von-admin hw_3 % curl -fsS -X POST http://127.0.0.1:8080/increment
{"greeting": "Всем привет!", "count": 1, "hostname": "62d10c8e0038", "storage": "sqlite"}%                                                       
admin@MacBook-Pro-von-admin hw_3 % curl -fsS -X POST http://127.0.0.1:8080/increment
{"greeting": "Всем привет!", "count": 2, "hostname": "62d10c8e0038", "storage": "sqlite"}%                                                       
admin@MacBook-Pro-von-admin hw_3 % curl -fsS -X POST http://127.0.0.1:8080/increment
{"greeting": "Всем привет!", "count": 3, "hostname": "62d10c8e0038", "storage": "sqlite"}%  

docker compose down
[+] down 2/2
 ✔ Container count-hw3-app-1 Removed                                                                                                         3.1s
 ✔ Network count-hw3_default Removed                                                                                                         0.1s
admin@MacBook-Pro-von-admin hw_3 % docker compose ps
NAME      IMAGE     COMMAND   SERVICE   CREATED   STATUS    PORTS
admin@MacBook-Pro-von-admin hw_3 % docker volume ls
DRIVER    VOLUME NAME
local     count-hw3_counter-data
admin@MacBook-Pro-von-admin hw_3 % docker compose up -d
[+] up 2/2
 ✔ Network count-hw3_default Created                                                                                                         0.0s
 ✔ Container count-hw3-app-1 Started                                                                                                         0.1s
admin@MacBook-Pro-von-admin hw_3 % curl http://127.0.0.1:8080/
{"greeting": "Всем привет!", "count": 3, "hostname": "7b245c736167", "storage": "sqlite"}% 

8 уровень:
compose.yaml
name: count-hw3

services:
  app:
    build: .
    ports:
      - "127.0.0.1:${A_PORT}:8000"
    environment:
      GREETING: ${GREETING}
      STORAGE: redis
      REDIS_URL: redis://redis:6379/0
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2)"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 3s
    depends_on:
      redis:
        condition: service_healthy

  redis:
    image: redis:7.4-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  redis-data:

docker compose down
docker compose up -d
docker compose ps
NAME                IMAGE              COMMAND                  SERVICE   CREATED          STATUS                    PORTS
count-hw3-app-1     count-hw3-app      "python -u app.py"       app       15 seconds ago   Up 9 seconds (healthy)    127.0.0.1:8080->8000/tcp
count-hw3-redis-1   redis:7.4-alpine   "docker-entrypoint.s…"   redis     15 seconds ago   Up 14 seconds (healthy)   6379/tcp
docker compose stop redis
docker compose ps
NAME                IMAGE              COMMAND                  SERVICE   CREATED         STATUS                   PORTS
count-hw3-app-1     count-hw3-app      "python -u app.py"       app       2 minutes ago   Up 2 minutes (healthy)   127.0.0.1:8080->8000/tcp
count-hw3-redis-1   redis:7.4-alpine   "docker-entrypoint.s…"   redis     2 minutes ago   Up 5 seconds (healthy)   6379/tcp
curl -w '%{http_code}' http://127.0.0.1:8080/healthz 
{"status": "alive"}200%             
curl -w '%{http_code}' http://127.0.0.1:8080/readyz 
{"error": "storage_unavailable"}503%     
curl -w '%{http_code}' -X POST http://127.0.0.1:8080/increment
{"error": "storage_unavailable"}503%   
docker compose start redis
docker compose ps  
[+] start 1/1
 ✔ Container count-hw3-redis-1 Started                                                                                                       0.1s
NAME                IMAGE              COMMAND                  SERVICE   CREATED          STATUS                                     PORTS
count-hw3-app-1     count-hw3-app      "python -u app.py"       app       13 minutes ago   Up 13 minutes (healthy)                    127.0.0.1:8080->8000/tcp
count-hw3-redis-1   redis:7.4-alpine   "docker-entrypoint.s…"   redis     13 minutes ago   Up 6 seconds (healthy)   6379/tcp
curl http://127.0.0.1:8080/ 
{"greeting": "Всем привет!", "count": 3, "hostname": "251dbffeb49f", "storage": "redis"}%  
curl -X POST http://127.0.0.1:8080/increment 
{"greeting": "Всем привет!", "count": 4, "hostname": "251dbffeb49f", "storage": "redis"}%  