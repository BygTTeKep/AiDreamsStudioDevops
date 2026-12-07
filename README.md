# AiDreamsStudioDevops

Общий nginx для подпроектов AiDreamsStudio. Принимает трафик на 80/443 и по домену проксирует в контейнеры через docker-сеть `aidreams`:

| Домен (env)                         | Контейнер     | Проект                 |
|-------------------------------------|---------------|------------------------|
| `MAIN_DOMAIN`, `www.MAIN_DOMAIN`    | `front:80`    | AiDreamsStudioFront    |
| `PARTNERS_DOMAIN`                   | `partners:80` | AiDreamsStudioPartners |
| `MOREADS_DOMAIN`                    | `moreads:80`  | AiDreamsStudioMoreADS  |
| `ADMIN_DOMAIN`                      | `admin:80`    | AiDreamsStudioAdmin    |

`/api` и WebSocket проксируют на бэкенд (`backend:3000`) сами фронты, у каждого свой nginx внутри контейнера. Запросы к неизвестным хостам и по IP отбрасываются.

## Структура

```
docker-compose.yml          nginx + certbot (профиль certbot)
nginx/http/*.conf.template  режим без TLS
nginx/https/*.conf.template режим с TLS и редиректом http → https
nginx/snippets/             общие куски: прокси, ACME, TLS
certs/                      /etc/letsencrypt (в git не попадает)
certbot/www/                webroot для ACME-проверки
```

Шаблоны превращаются в `conf.d/*.conf` при старте контейнера: `${MAIN_DOMAIN}`, `${PARTNERS_DOMAIN}` и
`${MOREADS_DOMAIN}` подставляются из env. envsubst образа подставляет только переменные окружения контейнера,
поэтому каждый домен должен быть перечислен и в `.env`, и в `environment` сервиса `nginx` в `docker-compose.yml`.
Шаблоны превращаются в `conf.d/*.conf` при старте контейнера: `${MAIN_DOMAIN}`, `${PARTNERS_DOMAIN}` и `${ADMIN_DOMAIN}` подставляются из env.

## Запуск

```bash
cp .env.example .env        # домены и NGINX_MODE

# порядок важен: сеть aidreams создаёт бэкенд
(cd ../AiDreamsStudio         && docker compose --profile app up -d --build)
(cd ../AiDreamsStudioFront    && docker compose up -d --build)
(cd ../AiDreamsStudioPartners && docker compose up -d --build)
(cd ../AiDreamsStudioMoreADS  && docker compose up -d --build)
(cd ../AiDreamsStudioAdmin    && docker compose up -d --build)
docker compose up -d
```

Перезапуск после правки конфигов или `.env`: `docker compose up -d --force-recreate nginx`.

## Новый сайт (пример — витрина MoreADS)

`moreads.aidreamsstudio.ru` проксируется в контейнер `moreads:80` (проект `AiDreamsStudioMoreADS`). Порядок:
бэкенд → витрина → общий nginx, потому что сеть `aidreams` создаёт бэкенд.

1. DNS: A-запись `moreads.aidreamsstudio.ru` указывает на сервер.
2. `.env`: `MOREADS_DOMAIN=moreads.aidreamsstudio.ru`; `NGINX_MODE=http`, пока нет сертификата.
3. Поднять сайт и nginx:

```bash
(cd ../AiDreamsStudio        && docker compose --profile app up -d --build)   # сеть aidreams
(cd ../AiDreamsStudioMoreADS && docker compose up -d --build)                 # moreads:80, наружу не публикуется
docker compose up -d                                                          # общий nginx на 80/443
```

4. Проверить, что сайт уже отвечает по http: `curl -I http://moreads.aidreamsstudio.ru` (ожидается `200`).
5. Выпустить сертификат, пока nginx в режиме `http` — в `https` он не стартует без сертификата нового домена,
   и лягут все сайты:

```bash
docker compose --profile certbot run --rm certbot \
  "certbot certonly --webroot -w /var/www/certbot --agree-tos --no-eff-email -m you@example.com -d moreads.aidreamsstudio.ru"
```

6. Включить https: поставить `NGINX_MODE=https` в `.env` и перезапустить nginx с certbot:

```bash
docker compose --profile certbot up -d --force-recreate
```

7. Проверить HTTPS и редирект:

```bash
curl -I https://moreads.aidreamsstudio.ru   # HTTP/2 200
curl -I http://moreads.aidreamsstudio.ru    # 301 → https://moreads.aidreamsstudio.ru/
```

Чеклист перед боевым запуском:

- [ ] в конфиге бэкенда (`AiDreamsStudio/internal/config/config.yml` или env) `moreads.public_url` =
      `https://moreads.aidreamsstudio.ru`, `moreads.main_url` = `https://aidreamsstudio.ru`;
- [ ] `subscriptions.redirect_url` / `fail_redirect_url` ведут на `https://moreads.aidreamsstudio.ru/account...`;
- [ ] `VITE_PUBLIC_URL` / `VITE_MAIN_URL` при сборке витрины — боевые домены;
- [ ] контейнеры `moreads` и `nginx` в сети `aidreams` (`docker network inspect aidreams`);
- [ ] сертификат `certs/live/moreads.aidreamsstudio.ru/` выпущен, `NGINX_MODE=https`, `/healthz` отвечает.

## Сертификаты

### Let's Encrypt

DNS-записи доменов должны указывать на сервер, nginx запущен в режиме `http`: он уже отдаёт `/.well-known/acme-challenge/`.

Сертификатов по одному на домен: `nginx/https` ждёт их в `certs/live/<MAIN_DOMAIN>/`,
`certs/live/<PARTNERS_DOMAIN>/` и `certs/live/<MOREADS_DOMAIN>/`. Папка называется по первому `-d`. Подставьте свои
домены и почту (на неё Let's Encrypt пишет об истекающих сертификатах):
Сертификатов три, по одному на домен: `nginx/https` ждёт их в `certs/live/<MAIN_DOMAIN>/`, `certs/live/<PARTNERS_DOMAIN>/` и `certs/live/<ADMIN_DOMAIN>/`. Если хоть одного файла нет, nginx в режиме `https` не стартует и ложатся все сайты: новый домен сначала выпускайте в режиме `http` (или при уже работающем `https` — certbot отвечает через тот же webroot), и только потом пересоздавайте nginx. Папка называется по первому `-d`. Подставьте свои домены и почту (на неё Let's Encrypt пишет об истекающих сертификатах):

```bash
# основной домен + www — один сертификат на оба имени
docker compose --profile certbot run --rm certbot \
  "certbot certonly --webroot -w /var/www/certbot --agree-tos --no-eff-email -m you@example.com -d aidreamsstudio.ru -d www.aidreamsstudio.ru"

# кабинет партнёров
docker compose --profile certbot run --rm certbot \
  "certbot certonly --webroot -w /var/www/certbot --agree-tos --no-eff-email -m you@example.com -d partners.aidreamsstudio.ru"

# витрина MoreADS
docker compose --profile certbot run --rm certbot \
  "certbot certonly --webroot -w /var/www/certbot --agree-tos --no-eff-email -m you@example.com -d moreads.aidreamsstudio.ru"
# админка
docker compose --profile certbot run --rm certbot \
  "certbot certonly --webroot -w /var/www/certbot --agree-tos --no-eff-email -m you@example.com -d admin.aidreamsstudio.ru"
```

`run --rm` создаёт одноразовый контейнер certbot: он выпускает сертификат в `certs/` и удаляется. Для проверки без лимитов Let's Encrypt добавьте `--dry-run`.

Затем в `.env` поставить `NGINX_MODE=https` и выполнить:

```bash
docker compose --profile certbot up -d --force-recreate
```

Так поднимутся nginx и certbot. Certbot проверяет продление раз в 12 ч, nginx перечитывает сертификаты раз в 6 ч.

### Свои сертификаты

Положите файлы в `certs/live/<домен>/fullchain.pem` и `certs/live/<домен>/privkey.pem` для каждого домена (для `www` подходит сертификат основного домена, если в нём есть `www`). Затем поставьте `NGINX_MODE=https` и запустите `docker compose up -d --force-recreate`. Certbot в этом случае не нужен.

HSTS выключен, его можно включить в `nginx/snippets/ssl.conf`, когда HTTPS заработает на всех доменах.
