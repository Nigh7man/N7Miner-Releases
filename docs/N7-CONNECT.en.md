# N7 Connect — Telegram monitoring

**[Русский](N7-CONNECT.md) · [English](N7-CONNECT.en.md)**

N7 Connect provides remote monitoring in Telegram. My Farm shows a combined overview and opens the Web UI for individual rigs, including statistics and logs. Access is read-only. The miner makes an outbound HTTPS/WSS connection on port 443, including behind NAT and CGNAT.

![My Farm mobile dashboard](images/n7-connect-my-farm-demo.png)

*My Farm demo.*

## Pair a miner

1. Add `--remote` to your usual command. On HiveOS, use **Extra config arguments**.
2. Wait for `Remote: Awaiting pairing [L]`. Press **L** to open pairing and scan the QR code. On Windows, press **C** to copy the complete pairing link.
3. Verify the rig name in the Mini App and select **Link miner**. The miner should display `Remote: Online`.
4. Open the official [@N7MinerConnectBot](https://t.me/N7MinerConnectBot) to view My Farm and individual rigs.

The local dashboard also offers **Connect Telegram** and **Copy pairing link**. Without a TUI, run `n7miner --remote-link` from the miner directory under the same system user; on Windows use `.\n7miner.exe --remote-link`.

## Renew or revoke access

Do not share one-time pairing links. If a link expires, reopen the pairing window or press **R**. To revoke access, select the rig in the Mini App and choose **Revoke access**.

To pair again after revocation, stop the miner. As the same system user, run `n7miner --remote-reset` (Windows: `.\n7miner.exe --remote-reset`), then start with `--remote` and approve the new link. The old key remains revoked on the server.
