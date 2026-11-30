# N7Miner — embedded Web UI

**[Русский](WEBUI.md) · [English](WEBUI.en.md)**

The read-only dashboard is embedded in the miner and needs no separate web server. View hashrate, effective hashrate, GPU power, temperatures and clocks, share statistics, active pool, history and logs.

![N7Miner embedded Web UI](images/n7miner-webui-demo.png)

*Dashboard screenshot with synthetic demo data.*

## Local access

Add `--webui` to your existing miner command and open [http://127.0.0.1:21550/ui/](http://127.0.0.1:21550/ui/) on the rig itself. If the API port has been changed, use the configured port. The option also works without the TUI.

## Trusted LAN access

Add `--webui-lan`. The miner detects a private IPv4 address and prints the dashboard URL. The default is HTTP on port 21551, e.g. `http://192.168.1.25:21551/ui/`.

- Specific private IP with HTTP: `--webui-lan 192.168.1.25 --webui-lan-http`.
- Different port: `--webui-lan-port 21551` (replace 21551 with the desired port).
- For HTTPS, specify a private IP and configure the TLS certificate and key in the LAN configuration directory; use `--webui-lan-config` if needed. Optional `--webui-lan-password` enables password authentication over HTTPS.

**Important:** automatic LAN mode uses unencrypted HTTP without a password. Enable it only on trusted networks. Do not forward its port to the public internet. For access from other networks, use [N7 Connect](N7-CONNECT.en.md).

On HiveOS, add these flags under **Extra config arguments** in the current Flight Sheet.
