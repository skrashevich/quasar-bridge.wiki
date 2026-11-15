[Главная и все разделы](Home)

<!-- guide:start 2241:2299 -->
# Автозапуск на Linux с systemd

Ниже — установка по шаблону для Debian/Ubuntu. Настроенные `config.json`,
`runtime.env` и `private/certs/server.{pem,key}` должны уже существовать.
Бинарник должен быть собран для архитектуры Linux-сервера. Перед
`systemctl enable --now` остановите ручной процесс через Ctrl+C в его терминале.

Если пользователь уже создан, пропустите `useradd`.

```sh
umask 077
sudo useradd --system --user-group --home-dir /opt/quasar-bridge \
  --shell /usr/sbin/nologin quasar-bridge
sudo install -d -m 755 /opt/quasar-bridge
sudo install -d -o root -g quasar-bridge -m 750 /etc/quasar-bridge
sudo install -m 755 bin/quasar-bridge /opt/quasar-bridge/quasar-bridge
```

Для cross-build
в команде `install` используйте имя соответствующего Linux-бинарника.
Удалите или обновите относительные `QUASAR_TLS_CERT`/`QUASAR_TLS_KEY` в `runtime.env`, если
они там заданы: окружение перекрывает абсолютные значения JSON. Относительные
пути считаются от `WorkingDirectory`, а не от расположения `config.json`.
Шаблон unit использует `/opt/quasar-bridge`, `/etc/quasar-bridge` и отдельного
пользователя; при другой установке измените unit или systemd override.


Подготовьте конфиг с абсолютными TLS-путями:

```sh
python3 - <<'PY'
import json
from pathlib import Path

config = json.loads(Path('config.json').read_text())
config['tls_cert'] = '/etc/quasar-bridge/server.pem'
config['tls_key'] = '/etc/quasar-bridge/server.key'
Path('private/config.systemd.json').write_text(json.dumps(config, indent=2) + '\n')
PY
sudo install -o root -g quasar-bridge -m 640 \
  private/config.systemd.json /etc/quasar-bridge/config.json
sudo install -o root -g quasar-bridge -m 640 runtime.env /etc/quasar-bridge/runtime.env
sudo install -o root -g quasar-bridge -m 640 \
  private/certs/server.pem /etc/quasar-bridge/server.pem
sudo install -o root -g quasar-bridge -m 640 \
  private/certs/server.key /etc/quasar-bridge/server.key
sudo install -m 644 scripts/quasar-bridge.service /etc/systemd/system/quasar-bridge.service
sudo systemctl daemon-reload
sudo systemctl enable --now quasar-bridge
sudo systemctl status quasar-bridge --no-pager
```


При реальном пересечении сети контейнеров и адреса LLM проверьте маршрут
командой `ip route get LLM_IP`. Необязательный шаблон
`scripts/quasar-host-route.service.example` берёт назначение, шлюз и интерфейс
из `/etc/quasar-bridge/route.env`; образец — `scripts/route.env.example`.
Основной сервис не включает этот маршрут автоматически.

<!-- guide:end -->

## Связанные разделы

- [Требования](Требования)
- [Сборка и первый запуск](Установка-на-сервер)
- [Доступ из сети и TLS](Сеть-и-TLS)
- [Подключение rooted-колонки к серверу](Подключение-колонки)

---

Источник: [docs/guide.md, PR #70, `183f233`](https://github.com/skrashevich/quasar-bridge/blob/183f2335c742ad1000911c6512cba83fcafff9da/docs/guide.md). [Оглавление](Home) · [Проверка переноса](Проверка-переноса).
