<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:202323,55:303635,100:e7ac80&text=BPTG&fontColor=f1d6b4&fontSize=58&fontAlignY=38&desc=Blood%20Pressure%20MQTT%20To%20Garmin%20Connect&descSize=20&descColor=f1d6b4&descAlignY=60" width="100%" alt="" />

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.13-e7ac80?style=for-the-badge&logo=python&logoColor=e7ac80&labelColor=303635)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-multi--arch-e7ac80?style=for-the-badge&logo=docker&logoColor=e7ac80&labelColor=303635)](https://github.com/mirecekd/bptg/pkgs/container/bptg)
[![MQTT](https://img.shields.io/badge/MQTT-broker-e7ac80?style=for-the-badge&logo=mqtt&logoColor=e7ac80&labelColor=303635)](https://mqtt.org/)
[![Garmin Connect](https://img.shields.io/badge/Garmin-Connect-e7ac80?style=for-the-badge&logo=garmin&logoColor=e7ac80&labelColor=303635)](https://connect.garmin.com)
[![License MIT](https://img.shields.io/badge/License-MIT-e7ac80?style=for-the-badge&labelColor=303635)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/mirecekd/bptg/docker-build.yml?branch=main&style=for-the-badge&label=BUILD&color=e7ac80&labelColor=303635)](https://github.com/mirecekd/bptg/actions)

[![Buy Me a Beer](https://img.shields.io/badge/If%20you%20like%20my%20work%20you%20can-Buy%20Me%20a%20Beer%20%F0%9F%8D%BA-e7ac80?style=for-the-badge&labelColor=303635)](https://buymeacoffee.com/mirecekd) [![PayPal](https://img.shields.io/badge/or%20send%20me%20a%20tip%20via-PayPal-e7ac80?style=for-the-badge&logo=paypal&logoColor=e7ac80&labelColor=303635)](https://www.paypal.me/mirecekd)

</div>

## 🚀 What is BPTG?

A small Docker container that bridges blood-pressure measurements published to MQTT into [Garmin Connect](https://connect.garmin.com). Garmin does not ingest readings from off-brand blood-pressure cuffs natively, so `bptg` does the manual entry for you: measure, and the reading shows up in your Garmin account.

## 🧠 How it works?

### 1. Listen
- `bptg` subscribes to an MQTT topic carrying blood-pressure measurements (JSON with `Systolic`, `Diastolic`, `Pulse`, `TimeStamp`).

### 2. Sign in once
- On startup `bptg` logs in to Garmin Connect. The DI OAuth tokens are persisted to `/data/garminconnect`, so restarts and image upgrades reuse them and do not re-authenticate. This avoids Garmin rate-limits.

### 3. Upload
- Every message is parsed and uploaded with the `garminconnect` library (`set_blood_pressure`). Duplicate or unavailable readings are skipped and a transient connection error is retried with exponential backoff, and an expired token is refreshed once.

## ✨ Features

- Multi-arch image (`linux/amd64`, `linux/arm64`) published to GHCR by GitHub Actions.
- Token-first Garmin login with a persisted token store.
- Retry with exponential backoff and jitter on connection errors (`UPLOAD_RETRIES`, `UPLOAD_BACKOFF`).
- Deduplication of identical consecutive payloads; `unavailable` readings are ignored.
- Values are coerced to integers, as `garminconnect` requires.

## 🛠️ Technology Stack

Python 3.13, `paho-mqtt`, `python-garminconnect` with `curl_cffi`, Docker (multi-arch), GitHub Actions.

## 📦 Get the image

Pre-built multi-arch images are published to GitHub Container Registry:

```bash
docker pull ghcr.io/mirecekd/bptg:latest
```

Available tags:

- `latest` - newest commit on `main`
- `vX.Y.Z` / `X.Y` - released versions
- `sha-<commit>` - exact commit

Build locally (optional):

```bash
git clone https://github.com/mirecekd/bptg
cd bptg
docker build -t mirecekd/bptg .
```

## ⚙️ Run

Create a Docker volume for the persisted Garmin tokens (one-off):

```bash
docker volume create bptg_garmin_tokens
```

Run the container (replace the values):

```bash
docker run -d \
  --name bptg \
  --restart unless-stopped \
  -e MQTT_BROKER=127.0.0.1 \
  -e MQTT_PORT=1883 \
  -e MQTT_USER=bptg \
  -e MQTT_PASS=bptg_secret \
  -e MQTT_TOPIC=miscale/USER/bp \
  -e MQTT_TTL=60 \
  -e GARMIN_USER=yourmail@domain.com \
  -e GARMIN_PASS=t0p53cr3t \
  -v bptg_garmin_tokens:/data/garminconnect \
  ghcr.io/mirecekd/bptg:latest
```

On the first start the container performs a credential login to Garmin Connect and saves the OAuth tokens into the volume. Every later restart (or image upgrade) reuses them.

> **Note:** Garmin accounts with MFA enabled are not supported - the credential login is non-interactive.

### Synology

On a Synology NAS the same `docker run` command works over SSH. In Container Manager just create a named volume or a shared folder mount for `/data/garminconnect`.

## 🧭 Configuration

| Variable             | Required | Default                | Description                                  |
|----------------------|:--------:|------------------------|----------------------------------------------|
| `MQTT_BROKER`        |    yes   | -                      | MQTT broker host                             |
| `MQTT_PORT`          |    yes   | -                      | MQTT broker port                             |
| `MQTT_USER`          |    yes   | -                      | MQTT username (also used as `client_id`)     |
| `MQTT_PASS`          |    yes   | -                      | MQTT password                                |
| `MQTT_TOPIC`         |    yes   | -                      | Topic to subscribe                           |
| `MQTT_TTL`           |    yes   | -                      | MQTT keep-alive (seconds)                    |
| `GARMIN_USER`        |    yes   | -                      | Garmin Connect e-mail                        |
| `GARMIN_PASS`        |    yes   | -                      | Garmin Connect password                      |
| `GARMIN_TOKENSTORE`  |    no    | `/data/garminconnect`  | Directory used for persisted DI OAuth tokens |
| `UPLOAD_RETRIES`     |    no    | `5`                    | Max Garmin upload attempts (exponential backoff) |
| `UPLOAD_BACKOFF`     |    no    | `2`                    | Initial retry delay in seconds, doubles each retry |
| `VERBOSE`            |    no    | `false`                | Set to `1`/`true` to enable DEBUG logging    |

With the defaults a failing upload is retried after about 2, 4, 8 and 16 seconds (each with +/-20 % jitter). The wait happens inside the MQTT callback, so keep the values small.

## 📨 Expected MQTT payload

```json
{
  "TimeStamp": "2025-01-01 08:30:00",
  "Systolic": 120,
  "Diastolic": 80,
  "Pulse": 65
}
```

If any of `Systolic`/`Diastolic`/`Pulse` is the literal string `"unavailable"`, the message is ignored. Identical consecutive payloads are deduplicated.

## 🙏 Credits

- **cyberjunky** - `python-garminconnect` library that powers the upload path: <https://github.com/cyberjunky/python-garminconnect>

## ☕ Support

If this project saves you time, consider buying me a coffee or sending a tip, it helps keep things going.

<div align="center">

[![Buy Me A Coffee](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/mirecekd) [![PayPal.me](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/donate/?business=LJ5ZF7Q9KMTRW&no_recurring=0&currency_code=USD)

</div>

## 📄 License

MIT License - see the `LICENSE` file for details.

## 👤 Author

Miroslav Dvorak - mirecekd@gmail.com

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:e7ac80,55:303635,100:202323" width="100%" alt="" />
