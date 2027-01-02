<div align="center">

# VLESS и Reality – как подключить, проверить и поставить свой сервер

<sub>Разбор ссылки vless://, приложения для всех устройств, ошибки из журнала и настройка Xray.</sub>

<h3><a href="docs/import.md">⚡ ДОБАВИТЬ VLESS В ПРИЛОЖЕНИЕ</a></h3>
<h3><a href="docs/oshibki.md">🔧 НЕ РАБОТАЕТ? РАЗОБРАТЬ ОШИБКУ</a></h3>
<h3><a href="https://aviamastersgh.github.io/vpn-free-russia/go/vless-readme/">🚀 НУЖЕН СТАБИЛЬНЫЙ VPN БЕЗ НАСТРОЙКИ?</a></h3>

</div>

---

## 🚀 Как начать

1. **Поставьте приложение.** Hiddify подходит для любого устройства.
2. **Добавьте подписку.** Скопируйте адрес и вставьте в приложение:

```text
https://raw.githubusercontent.com/aviamastersgh/vpn-free-russia/main/ru_configs.txt
```

3. **Запустите Real delay** и подключитесь к серверу с наименьшим числом.

[Подробно с названиями кнопок](docs/import.md)

---

## 📚 Инструкции

| Инструкция | Что узнаете |
|---|---|
| [Из чего состоит ссылка vless://](docs/ssylka.md) | Что значат flow, pbk, sni и sid |
| [VLESS Reality простыми словами](docs/vless-reality.md) | Чем отличается от TLS, Trojan и Hysteria2 |
| [Как добавить в приложение](docs/import.md) | Подписка и одна ссылка |
| [Как проверить](docs/testing.md) | Почему пинг есть, а интернета нет |
| [Ошибки из журнала](docs/oshibki.md) | timeout, REALITY, x509, no such host |
| [Свой сервер](docs/svoy-server.md) | Xray с Reality без домена |

---

## 🔍 Ссылка за 30 секунд

| Часть | Что это |
|---|---|
| `security=reality` | Маскировка под обычный сайт |
| `flow=xtls-rprx-vision` | Быстрый режим |
| `sni` | Сайт-маска |
| `pbk`, `sid` | Ключ и номер Reality |
| `#Название` | Подпись, её можно менять |

---

## ❓ FAQ

**Что такое VLESS простыми словами?** Способ, которым приложение VPN разговаривает с сервером. Вместе с Reality соединение похоже на обычный сайт. [Подробнее](docs/vless-reality.md).

**Где взять бесплатные ключи VLESS?** В подписке [vpn-free-russia](https://github.com/aviamastersgh/vpn-free-russia): серверы проверяются каждые 2 часа. Только VLESS отдельным файлом – в [vpn-configs-russia](https://github.com/aviamastersgh/vpn-configs-russia).

**Какое приложение открывает ссылки vless://?** Hiddify, v2rayNG, Happ, Karing, v2rayN и NekoBox. [Куда нажимать](docs/import.md).

**Почему VLESS подключён, а интернета нет?** Чаще всего сервер отвечает на пинг, но не пропускает трафик. Запустите Real delay и выберите другой. [Проверка](docs/testing.md).

**VLESS лучше OpenVPN и WireGuard?** Для сетей с блокировками – да: OpenVPN и WireGuard легко узнать. Там, где блокировок нет, WireGuard проще и быстрее.

**Нужен ли домен для своего сервера?** С Reality не нужен. [Установка за 15 минут](docs/svoy-server.md).

**Безопасно ли пользоваться чужим сервером VLESS?** Владелец видит, к каким сайтам вы подключаетесь, но не содержимое защищённых страниц. Банк и почту открывайте без публичного сервера.

---

<!-- network:start -->
## 🤝 Партнёры

Если оплатите по этой ссылке, проект получит процент. Цена для вас не меняется.

| Партнёр | Что предлагает |
|---|---|
| [Носок VPN](https://aviamastersgh.github.io/vpn-free-russia/go/vless-partner/) | Платный VPN в Telegram: до 10 устройств, трафик без ограничений, отдельные режимы для YouTube и мобильного интернета |

---

## 🔗 Другие наши проекты

| Проект | Что внутри |
|---|---|
| [Бесплатный VPN для России](https://github.com/aviamastersgh/vpn-free-russia) | Подписка с проверкой серверов каждые 2 часа и инструкции для любых устройств |
| [Прокси для Telegram](https://github.com/aviamastersgh/mtproto-free-russia) | MTProto с подключением в одно нажатие, обновление каждые 2 часа |
| [Бесплатные прокси HTTP и SOCKS5](https://github.com/aviamastersgh/free-proxy-russia) | Список с проверкой через HTTPS каждые 2 часа, по типам и странам |
| [Нейросети в России](https://github.com/aviamastersgh/free-ai-russia) | Чаты и API, которые работают без VPN, боты, промпты, модели на своём компьютере |
| [Бесплатные LLM API](https://github.com/aviamastersgh/awesome-free-llm-apis-ru) | Где дают бесплатный ключ: модели, лимиты, адреса и примеры кода |
| [n8n на русском](https://github.com/aviamastersgh/n8n-russia) | Готовые схемы автоматизации: Telegram, GigaChat, 1С, ВКонтакте, таблицы и ИИ-агенты |
| [VPN без лишних слов](https://github.com/aviamastersgh/vpn-articles) | Короткие разборы: почему VPN отваливается и что проверить |
| [Конфиги по протоколам](https://github.com/aviamastersgh/vpn-configs-russia) | Отдельные файлы VLESS, Trojan, Shadowsocks, VMess и Hysteria2 |
| [VPN с нуля за 7 шагов](https://github.com/aviamastersgh/vpn-guides-russia) | Курс для новичка: от выбора программы до раздельного трафика |
| [Проверка VPN-подписки](https://github.com/aviamastersgh/vpn-tools-russia) | Программа на Python: какие серверы из подписки отвечают с вашего компьютера |
| [Свой прокси для Telegram](https://github.com/aviamastersgh/telegram-proxy-russia) | MTProto и SOCKS5 на своём сервере через Docker |
<!-- network:end -->

---

## ⭐ Сохраните страницу

Пригодилось – поставьте звезду: так инструкцию легче найти другим.

<p align="center">
<a href="https://github.com/aviamastersgh/vless-russia"><strong>⭐ Поставить звезду</strong></a>
&nbsp; · &nbsp;
<a href="https://github.com/aviamastersgh/vless-russia/discussions"><strong>Задать вопрос</strong></a>
&nbsp; · &nbsp;
<a href="CONTRIBUTING.md"><strong>Как помочь</strong></a>
</p>

<p align="center"><sub>Ссылка на VPN партнёрская: проект получает процент, если вы оплатите.</sub></p>

<p align="center"><a href="LICENSE">MIT</a></p>
