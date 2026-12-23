<div align="center">

# ⚡ Infinity Xray

**A server-side Xray build for Remnawave Node: idle connections live longer, XHTTP stays responsive under load**

[![Release](https://img.shields.io/github/v/release/BloodyBaronDev/infinity-xray?style=flat-square&color=2ea44f)](https://github.com/BloodyBaronDev/infinity-xray/releases/latest)
![Xray](https://img.shields.io/badge/Xray-v26.11.9-informational?style=flat-square)
![Go](https://img.shields.io/badge/Go-1.27.3-00ADD8?style=flat-square&logo=go&logoColor=white)
![Remnawave Node](https://img.shields.io/badge/Remnawave_Node-3.4.6-7c3aed?style=flat-square)
[![License](https://img.shields.io/badge/license-MPL_2.0-blue?style=flat-square)](LICENSE)

**English** · [Русский](README.ru.md)

[Features](#-features) · [Results](#-results) · [Install](#-install) · [Settings](#️-settings) · [Build](#-build-from-source) · [Docs](#-docs)

</div>

---

Replaces the Xray inside [Remnawave Node](https://github.com/remnawave/node) with a one-line change in `docker-compose.yml`. Works with stock clients. Based on the official [XTLS/Xray-core](https://github.com/XTLS/Xray-core).

## ✨ Features

| | Feature | What it does | Limits |
|---|---|---|---|
| 💓 | **Hysteria keepalive** | Server sends QUIC keepalive during silence | Dead clients are still closed by QUIC timeouts |
| 🔁 | **Mux keepalive** | Empty Mux.Cool frames keep a quiet downlink alive through CDNs | Needs mux on the client |
| 🧩 | **Mux over XHTTP** | Server-side ban removed | Still banned for MASQUE |
| 🚦 | **HTTP/2 governor** | Lower latency for parallel requests under load | More CPU, yields bandwidth to competing TCP |
| 🛑 | **Bounded shutdown** | At most 7 s per Close, 1 s per error message | — |
| 📊 | **icstats** | Hysteria and mux counters, no traffic content | Non-mux connections not measured |
| 🔐 | **REALITY validation** | Bad keys and short IDs rejected before the listener starts | — |
| 🧱 | **TCP-only Mux.Cool** | UDP to `v1.mux.cool` goes through normal routing | — |
| ⏳ | **Delayed VLESS revoke** | Closes a removed user's connections if the key doesn't return | Off; VLESS only |
| 🚧 | **Per-user limits** | VLESS connection cap and total rate per email | Off; no Vision splice |
| 🎚 | **Rate tiers** | Separate rate for emails from a "free" list; emails from an "unlimited" list skip rate limits; lists reload from files without restart | Off; open connections keep the old tier until reconnect |
| 📈 | **Prometheus metrics** | Aggregates only, no users or addresses | Off; no auth |
| 🌙 | **Graceful drain** | Accepted connections finish before shutdown | Off; not for QUIC |
| ⏱ | **Start watchdog** | A hung Start exits the process with code 1 | — |

## 📈 Results

| Check | Without | With |
|---|---|---|
| 💓 Idle Hysteria connection | dies by 45 s | alive at 330 s |
| 🔁 Idle XHTTP + mux via CDN | dies by 90 s | alive at 330 s |
| 🚦 p95 of neighbour requests during a download, RTT 50 ms | 2411 ms | 309 ms |
| 🚦 Throughput against competing TCP | 84.9 Mbit/s | **34.2 Mbit/s** (governor's cost) |

0.2.0-rc.3 on a production node: 0 restarts, ~32% of one core at ~130 Mbit/s.
0.3.0 on a production node behind a CDN: "free" at 5 Mbit/s measured 4.8–4.9, regular at 13 Mbit/s measured 12.4–12.6, "unlimited" reached 72 Mbit/s over 3 streams; removing a key from the list restored the 13 Mbit/s limit.
Small samples, partly on earlier builds. Details and caveats: [TEST_RESULTS.md](TEST_RESULTS.md) (in Russian) and [reports](reports/).

[0.3.8](https://github.com/BloodyBaronDev/infinity-xray/releases/tag/v0.3.8) · [Нагрузочные тесты](reports/0.3.8-local.md) · [Замеры и выводы](reports/0.3.8-field.md)

## Версия 0.3.4

[Бинарники Linux и Windows amd64 и контрольные суммы](https://github.com/BloodyBaronDev/infinity-xray/releases/tag/v0.3.4) · [Результаты испытаний](https://github.com/BloodyBaronDev/infinity-xray/blob/v0.3.4/reports/0.3.4-local.md)

## 🐳 Install

The `ghcr.io/bloodybarondev/infinity-xray` image is built on `remnawave/node:3.4.6`. Only the service's `image` changes: ports, panel secret, volumes and everything else stay as they are.

**Requirements:** a working Remnawave Node on Docker Compose, `linux/amd64`.

### 1. Save the current state

Go to the node's directory (usually `/opt/remnanode`) and record what it runs now:

```bash
cd /opt/remnanode
cp docker-compose.yml docker-compose.yml.bak
docker inspect --format '{{.Image}}' remnanode > previous-image.txt
```

### 2. Swap the image

Change one line in `docker-compose.yml`:

```diff
 services:
   remnanode:
-    image: remnawave/node:latest
+    image: ghcr.io/bloodybarondev/infinity-xray:0.3.4
```

### 3. Restart the node

```bash
docker compose pull && docker compose up -d
```

> [!WARNING]
> The restart drops current client connections. Do it in a quiet hour.

### 4. Verify

```bash
docker exec remnanode xray version        # should show Infinity-Xray/v0.3.4
docker logs --tail 50 remnanode           # no startup errors
docker logs remnanode 2>&1 | grep icstats # a summary appears every 60 s
```

Check that the node is online in the panel and test real traffic with a client.

### 5. Configure (optional)

Set variables from [Settings](#️-settings) in the service's `environment`:

```yaml
services:
  remnanode:
    image: ghcr.io/bloodybarondev/infinity-xray:0.3.4
    environment:
      XRAY_IC_USER_MAX_CONNS: "8"               # VLESS connections per user
      XRAY_IC_METRICS_LISTEN: "127.0.0.1:9550"  # Prometheus metrics, local only
```

Rate tiers read plain files, one email per line (`#` starts a comment). Mount a host directory and point the variables at it:

```yaml
    volumes:
      - /opt/remnanode/ic:/var/lib/ic:ro
    environment:
      XRAY_IC_USER_RATE_DOWN_MBPS: "13"
      XRAY_IC_USER_RATE_UP_MBPS: "13"
      XRAY_IC_FREE_RATE_MBPS: "5"
      XRAY_IC_FREE_USERS_FILE: /var/lib/ic/free_users.txt
      XRAY_IC_UNLIMITED_USERS_FILE: /var/lib/ic/unlimited_users.txt
```

Files are re-read every 5 s when their mtime or size changes. Write them atomically (temp file + `mv`). A missing or unreadable file keeps the previous list.

Then run `docker compose up -d`.

### ↩️ Roll back

```bash
cp docker-compose.yml.bak docker-compose.yml
docker compose up -d
```

If the old tag has since moved, put the ID from `previous-image.txt` into `image`.

<details>
<summary><b>Standalone binary without Docker</b></summary>

The [release page](https://github.com/BloodyBaronDev/infinity-xray/releases/latest) has `xray-linux-amd64`, `xray-windows-amd64.exe`, `SHA256SUMS` and `build-info-*.json`.

```bash
curl -LO https://github.com/BloodyBaronDev/infinity-xray/releases/latest/download/xray-linux-amd64
curl -LO https://github.com/BloodyBaronDev/infinity-xray/releases/latest/download/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
install -m 755 xray-linux-amd64 /usr/local/bin/xray
xray version
```

The governor is off by default for the standalone binary: enable it with `XRAY_XHTTP_FLOW=on`.

</details>

## ⚙️ Settings

| Variable | Default | Meaning |
|---|---|---|
| `XRAY_IC_QUIC_KEEPALIVE` | `10` | QUIC keepalive interval, s; ≤0 disables |
| `XRAY_IC_MUX_KEEPALIVE` | `5` | Silence before mux keepalive, s (±35% jitter); ≤0 disables |
| `XRAY_IC_STATS` | `60` | icstats summary interval, s; ≤0 disables |
| `XRAY_XHTTP_FLOW` | `on` in Docker, off for the binary | Server-side governor |
| `XRAY_XHTTP_FLOW_COMPETE` | off | Experimental governor competition mode |
| `XRAY_IC_REVOKE_GRACE` | `0` | VLESS revoke delay, s; must exceed the panel's remove/add pause |
| `XRAY_IC_USER_MAX_CONNS` | `0` | VLESS connections per email, mux counts as one |
| `XRAY_IC_USER_RATE_DOWN_MBPS` | `0` | Total download limit per email, Mbit/s |
| `XRAY_IC_USER_RATE_UP_MBPS` | `0` | Total upload limit per email, Mbit/s |
| `XRAY_IC_FREE_RATE_MBPS` | `0` | Rate for emails from the free list, both directions, Mbit/s |
| `XRAY_IC_FREE_USERS_FILE` | unset | Free list file, one email per line |
| `XRAY_IC_UNLIMITED_USERS_FILE` | unset | Emails in this file skip all rate limits; wins over the free list |
| `XRAY_RESERVE_PREFIXES` | unset | Префиксы тегов резервных выходов через запятую. Пустое значение сохраняет обычное расписание. |
| `XRAY_IC_METRICS_LISTEN` | unset | `/metrics` address, e.g. `127.0.0.1:9550`; don't expose publicly |
| `XRAY_IC_DRAIN_SECONDS` | `0` | Wait for connections on shutdown, s |
| `XRAY_IC_START_TIMEOUT` | `60` | Start limit, s; ≤0 disables |

An explicit `xhttpSettings.extra.h2Flow.enabled` overrides `XRAY_XHTTP_FLOW`.

## 🛠 Build from source

Requires Python 3.11+, git, Go with toolchain auto-download; Docker for the image.

```bash
bash build.sh                # linux/amd64 binary
bash build.sh --full-checks  # plus extended governor tests
bash build.sh image          # plus a local Remnawave Node image
```

On Windows: `python build.py build`. Output: `out/<version>/linux-amd64/`. The scripts never install or publish anything.

| Xray-core | Commit | Go | Build tags | Remnawave Node |
|---|---|---|---|---|
| `v26.11.9` | `676eaf6` | `go1.27.3` | `http2legacy` | `3.4.6` |

The build checks the upstream commit and patch SHA256 from [`release.json`](release.json).

## 📚 Docs

- 🧪 [Test results](TEST_RESULTS.md) and [reports](reports/)
- 🛠 [Build, patch editing, checks and release](docs/DEVELOPMENT.md)
- 📝 [Changelog](CHANGELOG.md)
- 🧾 [Code origin](NOTICE.md)

All in Russian. Found a bug or have a question? Open an [issue](https://github.com/BloodyBaronDev/infinity-xray/issues). If this build helps you, a ⭐ helps others find it.

## 📄 License

[Mozilla Public License 2.0](LICENSE)

### Проверки резервных маршрутов и очереди XHTTP

При включённом режиме `burstObservatory` сначала проверяет все выходы. Основные проверяются как обычно. Для резерва задайте, например, `XRAY_RESERVE_PREFIXES=backup-,spare-`. При успешных основных пробах резерв проверяется один раз за окно `interval × sampling`. После отказа ранее доступного основного выхода или при отсутствии успешных основных проб резерв перепроверяется сразу, затем раз в `interval`. После восстановления частота снижается по окончании окна после сбоя. При `sampling=1` режим не действует. Порог выбора балансировщика остаётся прежним. Последний результат резерва может устареть до следующей пробы.

В версии 0.3.4 при отмене запроса до приёма нового пакета XHTTP закрывает соответствующую сессию. Это исключает ожидание пропущенного номера. Уже принятые номера подтверждаются без повторной передачи данных приложению. Клиенту может понадобиться переподключение. Если два GET используют одну активную сессию, повторный запрос получает 403.

| Счётчик в `/metrics` | Что учитывается |
|---|---|
| `infinity_xhttp_cancelled_total` | Отмена до приёма нового пакета |
| `infinity_xhttp_cancelled_waiting_total` | Часть отмен, произошедших во время ожидания места |
| `infinity_xhttp_cancelled_accepted_total` | Отмена обнаружена при проверке непосредственно после записи в канал |
| `infinity_xhttp_duplicates_total` | Повтор ранее принятого номера |
| `infinity_xhttp_closed_waiting_total` | Очередь закрылась, пока запись ожидала места |

Счётчики относятся ко всему процессу. Для одной операции возможны пересечения. Код 499 регистрирует обратный прокси, поэтому совпадение суммарных чисел не ожидается.

В локальном `/metrics` метрики `infinity_xhttp_*` показывают число попыток записи и незавершённых операций, суммарную и максимальную длительность записи, число записей от 1 и 10 секунд, наблюдаемый максимум глубины канала и буфера переупорядочения, случаи полного канала и превышения лимита переупорядочения. Показатели общие для процесса. Полный канал в момент наблюдения сам по себе не доказывает задержку. Сопоставляйте прирост счётчиков с ошибками HTTP за тот же интервал.
