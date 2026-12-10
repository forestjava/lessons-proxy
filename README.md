# lessons-proxy

Общий входящий реверс-прокси учебного сервера `89.125.58.64`.

На сервере живут проекты нескольких студентов, а порты 80 и 443 у машины одни.
Поэтому их занимает только этот контейнер (`proxy-nginx`): он принимает HTTPS
на `*.blizu.club`, снимает TLS одним wildcard-сертификатом и по имени поддомена
отправляет запрос в нужный контейнер студента через общую docker-сеть `proxy`.
Проекты студентов наружу порты не публикуют.

```
Интернет ──443──> proxy-nginx ──(сеть proxy)──> <имя>-frontend:80
                                           └──> <имя>-backend:3000   (/api/...)
```

Сейчас настроены:

| Поддомен                            | `/`                                 | `/api/`                              |
|-------------------------------------|-------------------------------------|--------------------------------------|
| `krmoff23.blizu.club`               | `krmoff23-frontend:80`              | `krmoff23-backend:3000`              |
| `sterk2020.blizu.club`              | `sterk2020-frontend:80`             | `sterk2020-backend:3000`             |
| `taskmanager-sterk2020.blizu.club`  | `taskmanager-frontend:80`           | `taskmanager-backend:3000`           |
| `tasktracker.blizu.club`            | `krmoff23-tasktracker-frontend:80`  | `krmoff23-tasktracker-backend:3000`  |

Сам `blizu.club` проектам не отдаётся: на `https://blizu.club/` висит
проверочная страница (см. ниже), остальные пути там отвечают 404.

HTTP (порт 80) для `blizu.club` и `*.blizu.club` редиректится на HTTPS.
Неизвестный поддомен получает 404. Если контейнер студента не запущен, nginx
всё равно стартует, а этот поддомен отдаёт 502.

## Запуск

На сервере репозиторий лежит в `/opt/lessons-proxy`, все команды ниже
выполняются из этой папки.

1. Один раз на сервере создать общую сеть:

   ```sh
   docker network create proxy
   ```

2. Положить сертификат в `certs/` (в git они не попадают):

   ```
   certs/fullchain.pem   # сертификат + цепочка
   certs/privkey.pem     # закрытый ключ
   ```

   ```sh
   chmod 600 certs/privkey.pem
   ```

3. Запустить:

   ```sh
   docker compose up -d
   ```

4. Открыть в браузере `https://blizu.club/`. Должна появиться строка:

   > Если вы нормально видите эту страницу, значит доменное имя blizu.club
   > успешно привязано к данному серверу.

   Если она видна без предупреждения о сертификате и русские буквы не
   превратились в кракозябры, то DNS, порты 80/443, прокси и сертификат в
   порядке. Из консоли:

   ```sh
   curl -sI http://blizu.club/     # 301 на https://blizu.club/
   curl -s https://blizu.club/     # HTML с этой строкой
   ```

Проверить конфиг и посмотреть логи:

```sh
docker compose config                                # валидность compose-файла
docker compose run --rm --no-deps nginx nginx -t     # валидность nginx.conf
docker compose logs -f nginx
```

## Как добавить свой маршрут

### 1. Свой проект: container_name и сеть proxy

В `docker-compose.yml` своего проекта:

- задать уникальные `container_name` с префиксом своего имени: по ним прокси
  находит контейнеры (имена сервисов вроде `frontend` у всех одинаковые, а
  имена контейнеров на сервере уникальны);
- подключить контейнеры к внешней сети `proxy`;
- **не** публиковать порты 80/443 и не поднимать перед проектом свой
  Caddy/nginx/Traefik: эти порты занимает общий прокси, HTTPS и сертификат
  тоже даёт он (`ports:` для фронта и бэка вообще не нужен).

```yaml
services:
  frontend:
    build: ./frontend
    container_name: ivanov-frontend      # nginx внутри слушает 80
    restart: unless-stopped
    networks: [default, proxy]

  backend:
    build: ./backend
    container_name: ivanov-backend       # слушает 0.0.0.0:3000
    restart: unless-stopped
    networks: [default, proxy]

  db:
    image: postgres:16
    networks: [default]                  # базу в proxy не подключаем

networks:
  proxy:
    external: true
```

Бэкенд сам обслуживает пути с префиксом `/api/...`: прокси передаёт путь
как есть, `https://ivanov.blizu.club/api/users` придёт в бэкенд как
`/api/users`.

### 2. Блок server в nginx.conf

В `nginx.conf` этого репозитория добавить в конец блока `http { ... }`:

```nginx
server {
    listen       443 ssl;
    http2        on;
    server_name  ivanov.blizu.club;

    location / {
        set $upstream http://ivanov-frontend:80;
        proxy_pass $upstream;
    }

    location /api/ {
        set $upstream http://ivanov-backend:3000;
        proxy_pass $upstream;
    }
}
```

Сертификат, заголовки и редирект с HTTP прописывать не нужно: они общие и уже
заданы выше в файле. DNS тоже: `*.blizu.club` уже смотрит на сервер.

Важно: `proxy_pass` только через переменную и **без** `/` в конце.
С `proxy_pass http://ivanov-backend:3000;` nginx резолвит имя при старте:
если этого контейнера нет, после перезапуска прокси не поднимется ни у кого.

### 3. Запушить и применить на сервере

Изменение `nginx.conf` закоммитить и запушить в этот репозиторий, затем на
сервере:

```sh
cd /opt/lessons-proxy
git pull
docker compose run --rm --no-deps nginx nginx -t   # проверить новую версию
docker compose restart nginx                       # применить
```

Если `nginx -t` ругается, `restart` не делать: с ошибкой в конфиге nginx не
стартует, и прокси ляжет у всех. Сначала исправить ошибку и запушить исправление.

Почему не `nginx -s reload`: `nginx.conf` смонтирован в контейнер отдельным
файлом, а `git pull` записывает файл заново. Работающий контейнер после этого
продолжает видеть старую версию, поэтому `docker exec proxy-nginx nginx -t` и
`nginx -s reload` проверят и применят старый конфиг. `docker compose run`
поднимает временный контейнер (без портов), который видит актуальный файл, а
`restart` перемонтирует его в рабочий. Перерыв на restart около секунды.

## Сертификат

Wildcard-сертификат на `blizu.club` и `*.blizu.club` выпущен у регистратора
и действует **до 10.03.2027**.

При продлении: скачать у регистратора новые файлы, заменить ими
`certs/fullchain.pem` и `certs/privkey.pem` (имена те же) и перечитать конфиг:

```sh
docker exec proxy-nginx nginx -t
docker exec proxy-nginx nginx -s reload
```

Проверить срок действия:

```sh
openssl x509 -in certs/fullchain.pem -noout -subject -enddate
```
