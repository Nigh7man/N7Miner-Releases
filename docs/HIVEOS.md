# N7Miner — HiveOS Setup

**[Русский](HIVEOS.ru.md) · [English](HIVEOS.md)**

Use the Custom Miner package from the official [GitHub Releases](https://github.com/Nigh7man/N7Miner-Releases/releases).

## Secure pools and Power Limit (v0.1.136)

For **Stratum over TLS (SSL)**, set the pool address to `stratum+ssl://POOL_HOST:TLS_PORT`. Use the TLS port provided by your pool. A pool address without a TLS scheme remains unencrypted.

To set a Power Limit for NVIDIA GPUs from the miner, add this under **Flight Sheet → Extra config arguments**:

```text
--pl 250
```

This requests a **250 W** limit. You can also use a percentage of the card's default limit, such as `--pl 80%`, or comma-separated values for multiple GPUs. On normal exit, the previous limit is restored unless `--no-reset-oc` is used.

[More CLI settings](CLI.md)

## Power Save (v0.1.138)

NVIDIA Power Save supports levels `0`–`3`. Add this in **Flight Sheet → Extra config arguments**:

```text
--ps 1
```

Level `0` disables Power Save, while levels `1`–`3` select power-efficiency profiles. **Root** permissions and compatible GPU/driver are required. Power Save is independent of Power Limit (`--pl`) and AutoOC.

**Power Save tested on HiveOS with NVIDIA drivers `610.43.03` and `615.71.10`.**

[Power Save guide](POWER-SAVE.en.md)

## AutoOC

To use NVIDIA AutoOC, set the GPU's **Lock Core Clock** and starting **Core Clock** offset in HiveOS. **For PearlHash (PRL), prefer a 405 MHz memory lock** on compatible GPUs/drivers: add `--mclock 405` to **Extra config arguments**. If 405 MHz is unavailable, use **Lock Memory Clock = 810 MHz** instead. Add `--autooc`, apply the Flight Sheet and restart the miner. AutoOC only tunes the core offset.

**[AutoOC guide (English)](AUTOOC.en.md)** · **[Инструкция AutoOC (русский)](AUTOOC.md)**

## GeForce RTX 405 MHz memory clock (experimental)

The experimental 405 MHz memory-clock mode has been tested with NVIDIA driver **`610.43.03`** on compatible **RTX 20/30/40/50-series** GPUs. On HiveOS, install or update the driver using:

```bash
nvidia-driver-update 610.43.03
```

Then add `--mclock 405` under **Flight Sheet → Extra config arguments**. This requires **root**. To use it with `--autooc`, first configure a **locked core clock**. Compatibility depends on the GPU and rig.

[Command line reference and requirements](CLI.md)

## CMP compute unlock (experimental in v0.1.133)

The standard HiveOS package supports an experimental compute unlock workflow for compatible CMP 40HX, 50HX, 70HX, 90HX and some 170HX models. CMP 30HX is not supported. Compatibility depends on the exact NVIDIA Open driver version and current kernel headers.

Under **Flight Sheet → Extra config arguments**, start with `--cmp check`. Use `--cmp unlock` to download the matching [CMP Driver Pack v5](https://github.com/Nigh7man/N7Miner-Releases/releases/tag/cmp-driver-pack-v5), build the kernel module and attempt a reboot. If the automatic reboot fails, check the **Event log**. Use `--cmp restore` to return to the stock module.

**Unlock is off by default.** Check GPU and driver compatibility using `--cmp check` before enabling it.

[English CMP guide](CMP-HIVEOS.en.md) · [Инструкция CMP на русском](CMP-HIVEOS.md)

## Web UI and N7 Connect (v0.1.142)

Add the desired flags to **Flight Sheet → Extra config arguments**: `--webui-lan` for dashboard access from a trusted LAN or `--remote` for Telegram monitoring. They may be enabled together. To pair, use the Web UI pairing link or run `n7miner --remote-link` from the running miner's directory as the same system user.

[Web UI](WEBUI.en.md) · [N7 Connect](N7-CONNECT.en.md)

## Flight Sheet

1. Add your **PRL wallet** in HiveOS.
2. Copy the JSON for your pool below.
3. Open **Flight Sheets → Import from Clipboard**, paste it and import.
4. Select/confirm your PRL wallet and apply the Flight Sheet.

The miner is downloaded directly from the official N7Miner GitHub Release.

#### Kryptex

```json
{
  "name": "N7Miner PRL - Kryptex",
  "isFavorite": false,
  "items": [
    {
      "coin": "PRL",
      "pool_ssl": false,
      "wal_id": 0,
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "n7miner",
      "miner_config": {
        "url": "prl.kryptex.network:7048",
        "algo": "pearlhash",
        "pass": "x",
        "miner": "n7miner",
        "template": "%WAL%.%WORKER_NAME%",
        "install_url": "https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/n7miner-0.1.143_universal_hive_x64.tar.gz",
        "user_config": ""
      },
      "pool_geo": []
    }
  ]
}
```

#### HeroMiners

```json
{
  "name": "N7Miner PRL - HeroMiners",
  "isFavorite": false,
  "items": [
    {
      "coin": "PRL",
      "pool_ssl": false,
      "wal_id": 0,
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "n7miner",
      "miner_config": {
        "url": "de.pearl.gfwroute.com:1200",
        "algo": "pearlhash",
        "pass": "x",
        "miner": "n7miner",
        "template": "%WAL%.%WORKER_NAME%",
        "install_url": "https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/n7miner-0.1.143_universal_hive_x64.tar.gz",
        "user_config": ""
      },
      "pool_geo": []
    }
  ]
}
```

#### LuckyPool

```json
{
  "name": "N7Miner PRL - LuckyPool",
  "isFavorite": false,
  "items": [
    {
      "coin": "PRL",
      "pool_ssl": false,
      "wal_id": 0,
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "n7miner",
      "miner_config": {
        "url": "pearl-eu2.luckypool.io:3360",
        "algo": "pearlhash",
        "pass": "x",
        "miner": "n7miner",
        "template": "%WAL%.%WORKER_NAME%",
        "install_url": "https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/n7miner-0.1.143_universal_hive_x64.tar.gz",
        "user_config": ""
      },
      "pool_geo": []
    }
  ]
}
```

---

[← Back to N7Miner](../README.md)

## Quantus (QTC)

Add a QTC wallet and import the configuration for your pool. Set Hash algorithm to `quantus`. Use TCP and a QTC wallet, not a PRL wallet. [Quantus guide](QUANTUS.en.md).

#### Kryptex (QTC)

```json
{
  "name": "N7Miner QTC - Kryptex",
  "isFavorite": false,
  "items": [
    {
      "coin": "QTC",
      "pool_ssl": false,
      "wal_id": 0,
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "n7miner",
      "miner_config": {
        "url": "qtc.kryptex.network:7049",
        "algo": "quantus",
        "pass": "x",
        "miner": "n7miner",
        "template": "%WAL%.%WORKER_NAME%",
        "install_url": "https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/n7miner-0.1.143_universal_hive_x64.tar.gz",
        "user_config": ""
      },
      "pool_geo": []
    }
  ]
}
```

#### HeroMiners (QTC)

```json
{
  "name": "N7Miner QTC - HeroMiners",
  "isFavorite": false,
  "items": [
    {
      "coin": "QTC",
      "pool_ssl": false,
      "wal_id": 0,
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "n7miner",
      "miner_config": {
        "url": "de.quantus.herominers.com:1155",
        "algo": "quantus",
        "pass": "x",
        "miner": "n7miner",
        "template": "%WAL%.%WORKER_NAME%",
        "install_url": "https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/n7miner-0.1.143_universal_hive_x64.tar.gz",
        "user_config": ""
      },
      "pool_geo": []
    }
  ]
}
```

#### LuckyPool (QTC)

```json
{
  "name": "N7Miner QTC - LuckyPool",
  "isFavorite": false,
  "items": [
    {
      "coin": "QTC",
      "pool_ssl": false,
      "wal_id": 0,
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "n7miner",
      "miner_config": {
        "url": "eu.lproute.com:5660",
        "algo": "quantus",
        "pass": "x",
        "miner": "n7miner",
        "template": "%WAL%.%WORKER_NAME%",
        "install_url": "https://github.com/Nigh7man/N7Miner-Releases/releases/download/v0.1.143/n7miner-0.1.143_universal_hive_x64.tar.gz",
        "user_config": ""
      },
      "pool_geo": []
    }
  ]
}
```
