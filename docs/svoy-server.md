# Свой сервер VLESS Reality: установка Xray за 15 минут

Свой сервер не делят с вами тысячи людей, поэтому он живёт дольше публичных. Понадобится VPS за границей с Ubuntu или Debian. Домен не нужен.

## 1. Поставьте Xray

Подключитесь по SSH и выполните команду из [официального установщика](https://github.com/XTLS/Xray-install):

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

## 2. Создайте ключи

```bash
xray uuid
xray x25519
openssl rand -hex 8
```

Запишите четыре значения: UUID, `PrivateKey`, `Password (PublicKey)` и короткий номер из последней команды.

## 3. Запишите настройки

Файл `/usr/local/etc/xray/config.json`. Замените слова заглавными буквами:

```json
{
  "log": {"loglevel": "warning"},
  "inbounds": [{
    "port": 443,
    "protocol": "vless",
    "settings": {
      "clients": [{"id": "ВАШ_UUID", "flow": "xtls-rprx-vision"}],
      "decryption": "none"
    },
    "streamSettings": {
      "network": "raw",
      "security": "reality",
      "realitySettings": {
        "target": "www.example.com:443",
        "serverNames": ["www.example.com"],
        "privateKey": "ВАШ_PRIVATE_KEY",
        "shortIds": ["ВАШ_НОМЕР"]
      }
    }
  }],
  "outbounds": [{"protocol": "freedom"}]
}
```

Вместо `www.example.com` возьмите крупный зарубежный сайт, который открывается у вас без VPN, поддерживает TLS 1.3 и не стоит за Cloudflare.

## 4. Проверьте и запустите

```bash
xray run -test -config /usr/local/etc/xray/config.json
systemctl restart xray
systemctl status xray --no-pager
```

Ответ `Configuration OK` значит, что ошибок в файле нет.

## 5. Соберите ссылку

```text
vless://ВАШ_UUID@IP_СЕРВЕРА:443?type=tcp&security=reality&flow=xtls-rprx-vision&sni=www.example.com&fp=chrome&pbk=ВАШ_PUBLIC_KEY&sid=ВАШ_НОМЕР#Мой сервер
```

[Добавьте её в программу](import.md).

## Защитите сервер

- Входите по SSH-ключу, а не по паролю.
- Откройте в файрволе только SSH и 443: `ufw allow OpenSSH && ufw allow 443/tcp && ufw enable`.
- Обновляйте систему: `apt update && apt upgrade`.
- Ссылку отправляйте только своим: за трафик с сервера отвечаете вы.

Не хотите настраивать через терминал? Есть панели с окном в браузере, например 3x-ui. Поставьте сложный пароль и закройте панель от посторонних.

<p><a href="../README.md"><strong>← К содержанию</strong></a></p>
