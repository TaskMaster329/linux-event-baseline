# Offline / air-gapped `.deb` install

Для серверов **без доступа в интернет**. Пакет содержит:

- дерево `/opt/leba` (код, compose, systemd units, скрипты)
- архив Docker-образов: `leba-api`, `leba-frontend`, `postgres:16-alpine`, `nginx:1.27-alpine`
- маркер `offline/.airgap` → `systemd-exec` никогда не делает `pull`/`build`
- опционально: `.deb` Docker Engine (`LEBA_BUNDLE_DOCKER=1`)

Сборка пакета делается на машине **с** Docker и сетью; на целевой хост уносится один файл `.deb`.

## Сборка

На Linux (amd64) с Docker Compose v2:

```bash
git clone https://github.com/TaskMaster329/linux-event-baseline.git
cd linux-event-baseline
git checkout v1.7.11   # или нужный тег

# Только образы LEBA (+ postgres/nginx). Docker на целевом хосте уже есть.
./scripts/build-offline-deb.sh

# Или вместе с Docker Engine .debs (Ubuntu 22.04 jammy):
LEBA_BUNDLE_DOCKER=1 LEBA_DOCKER_CODENAME=jammy ./scripts/build-offline-deb.sh

# Ubuntu 24.04:
LEBA_BUNDLE_DOCKER=1 LEBA_DOCKER_CODENAME=noble ./scripts/build-offline-deb.sh

# Debian 12:
LEBA_BUNDLE_DOCKER=1 LEBA_DOCKER_DISTRO=debian LEBA_DOCKER_CODENAME=bookworm \
  ./scripts/build-offline-deb.sh
```

Артефакт: `dist/leba_<version>_amd64.deb` (обычно сотни МБ — это нормально).

## Установка на изолированном хосте

```bash
# скопировать .deb любым офлайн-каналом (USB, scp из DMZ, …)
sudo dpkg -i leba_1.7.11_amd64.deb
```

`postinst`:

1. при необходимости ставит Docker из `offline/docker-debs`
2. `docker load` образов
3. пишет `deploy/.env` + self-signed TLS
4. `systemctl enable --now leba`
5. печатает первичный admin email/password

UI: `https://<ip>:443/` (self-signed).

Файл пароля: `/opt/leba/data/initial_admin_credentials.txt` — удалите после входа.

## Требования к целевому хосту

| Компонент | Нужно |
|-----------|--------|
| ОС | Ubuntu 22.04/24.04 или Debian 12 (amd64) |
| Docker | Уже установлен **или** пакет собран с `LEBA_BUNDLE_DOCKER=1` |
| Порты | 443 (HTTPS), 80 (redirect) |
| Диск | ≥ 5–10 ГБ свободно |

## Обновление в air-gap

Обычные GitHub Updates **не работают** (в offline `.env` `GITHUB_REPO` пустой).

Новая версия:

```bash
sudo dpkg -i leba_<new>_amd64.deb
# data/ и volume postgres сохраняются; образы перезагружаются из пакета
```

## Проверка

```bash
systemctl status leba
docker images | grep -E 'leba-|postgres|nginx'
curl -fk https://127.0.0.1/api/health
cat /opt/leba/offline/MANIFEST.txt
```

## Удаление

```bash
sudo dpkg -r leba          # оставляет /opt/leba/data и volume
sudo LEBA_PURGE_DATA=1 dpkg -P leba   # полное уничтожение данных
```
