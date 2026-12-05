# savilovoa.me — сайт-визитка и схема Reality

Статический сайт без сборки и внешних зависимостей (шрифты — системные, JS — локальный).
Это одновременно нормальная визитка и «прикрытие» для VLESS+Reality, где `dest` — этот же сайт.

**Домен:** `savilovoa.me`
**Владелец:** Олег Савилов — `savilovoa@gmail.com`, Telegram `@savilovoa`

## 1. Что осталось заменить

Имя, домен и контакты уже проставлены. Проверьте по желанию:

| Где | Что |
|---|---|
| `index.html` | при необходимости добавьте GitHub в блок «Контакты» (сейчас только e-mail и Telegram) |
| `favicon.svg` | монограмма `ОС` — можно заменить на свой знак |

Тексты собраны из резюме: архитектура, 1С, MES на БСП, терминалы Python/FastAPI,
CI/CD, агентный цикл тест→разработка→проверка.

## 2. Раскладка на сервере

```
/var/www/site/            <- содержимое этого каталога (webroot)
  index.html
  assets/style.css
  assets/main.js
  favicon.svg
  robots.txt
  deploy/                 <- служебное, наружу закрыто в nginx
/etc/nginx/sites-available/savilovoa.me
/etc/systemd/system/xray.service
```

`deploy/` можно и просто не копировать на сервер — nginx-конфиг закрывает его на всякий случай.

## 3. DNS

A-запись `savilovoa.me` → IP немецкого VPS. `www` не обязателен (см. примечание в конце
`nginx.conf.example`, если понадобится).

## 4. Сертификат (Let's Encrypt)

Порт 80 свободен (Reality на 443). Первичный выпуск:

```bash
sudo mkdir -p /var/www/certbot
sudo certbot certonly --webroot -w /var/www/certbot -d savilovoa.me
```

Сертификат должен быть валидным и покрывать `savilovoa.me` — иначе Reality-dest не отдаст
правильный handshake.

## 5. nginx

```bash
sudo cp deploy/nginx.conf.example /etc/nginx/sites-available/savilovoa.me
sudo ln -s /etc/nginx/sites-available/savilovoa.me /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

nginx слушает `127.0.0.1:8443` (TLS 1.3 + h2) — это и есть точка, куда смотрит Reality.

Альтернатива без «своего» dest: в `realitySettings` поставить внешний европейский сайт
(`dest: "www.example-cdn.de:443"`, `serverNames: ["www.example-cdn.de"]`) и вообще не
поднимать nginx для прокси — но тогда по вашему домену будет открываться чужой сайт.

## 6. Xray / Reality

Возьмите `deploy/xray-reality.example.json`, подставьте:
- `PUT-UUID-HERE` — сгенерируйте: `xray uuid`
- `PUT-REALITY-PRIVATE-KEY-HERE` — `xray x25519` (пара private/public)
- `serverNames` — уже `["savilovoa.me"]`
- `shortIds` — свои hex-строки

Ключевое:
- Xray слушает **443** (публичный), `dest = 127.0.0.1:8443`, `network = tcp`, `security = reality`.
- `xver = 0`, `flow = xtls-rprx-vision` у клиента.
- Публичный ключ (`x25519` → public) и `shortId` — в клиентское приложение.

```bash
sudo systemctl enable --now xray
sudo systemctl status xray
```

## 7. Проверка

1. Браузером открыть `https://savilovoa.me` — должен показаться **этот сайт** (через Reality→nginx).
2. Клиентом (v2rayN/NekoBox/Streisand) с UUID/публичным ключом/SNI `savilovoa.me`/shortId —
   проверить выход в интернет.
3. `curl -sI https://savilovoa.me` — TLS 1.3, HTTP/2, сертификат на `savilovoa.me`.

## 8. Важно

- **Cloudflare перед этим не ставить** — Reality нужен прямой TCP до реального сервера.
- Держите `certbot renew` в таймере: истёк сертификат → встал и сайт, и handshake.
- **Nightscout сюда не тащите**: критичный медицинский сервис не должен зависеть от
  ноды, которую могут заблокировать и пересоздать со сменой IP. Отдельный хост/поддомен.
- Обновление сайта: `rsync -av --delete --exclude deploy ./ user@vps:/var/www/site/`

## Локальный просмотр

```bash
python -m http.server 8000
# открыть http://localhost:8000
```
