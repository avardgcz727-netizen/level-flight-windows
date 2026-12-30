# Level Flight · Windows quick start

[Download v1.0.0](https://github.com/avardgcz727-netizen/level-flight-windows/releases/download/v1.0.0/LevelFlight.exe) · [Русский](GUIDE.ru.md) · [Overview](README.md)

## 1. Check your copy

Download **LevelFlight.exe** from the release. You only need this file. It is an unsigned Windows x64 application. In PowerShell, open the download folder and run `Get-FileHash .\LevelFlight.exe -Algorithm SHA256`. Compare the result with [SHA256SUMS.txt](SHA256SUMS.txt). If they differ, do not run the file.

## 2. Bring your own profiles

Open **Import** and choose **Open file…** or paste the links, one per line. Click **Add** for pasted text. Never post a subscription link, password or database in a public issue.

![Importing a file or pasting an HTTPS subscription](profiles-en.png)

- Supported inputs include TXT, Base64 lists, JSON with an `outbounds` list, and compatible SQLite databases with `groups` and `profiles` tables. The database is opened read-only.
- HTTPS subscriptions refresh manually. Direct links are required. The client does not follow redirects and caps a response at 8 MiB. Refresh adds profiles and keeps existing entries.
- Supported profiles include SOCKS5, HTTP CONNECT, VLESS over TLS, Trojan over TLS and Hysteria2. Some configurations are unsupported, including REALITY, XTLS Flow, multiplexing and disabled TLS verification. Clear **Compatible** on **Routes** to see unavailable profiles.

## 3. Choose a route for each app

1. Open **Settings** and check the two network adapters. With one connection, choose **Adapter 1** on **Routes** to use it for both channels. Choose **Split** for two adapters.
2. On **Routes**, use **Auto-select** to find working profiles, or use **Test all** to compare response times. Assign a compatible profile to both **System** and **Downloads**. The same profile can serve both.
3. Leave **TUN IPv4** off and click **Start proxy**. Wait for the local ports to open. Both channels must pass their initial checks.
4. In a proxy-aware app choose **SOCKS5**, enter `127.0.0.1` and the port shown for the desired channel. Local ports also support HTTP CONNECT. Use the **Downloads** port for qBittorrent. Only TCP is forwarded.
5. Load a page or download a file. The graph and byte counters should change on the selected route. After **Stop**, remove the proxy setting in the other app if you want to connect directly.

![Adapter selection, backup profiles and domain rules](settings-en.png)

**Backup profiles.** Enable checks every 45 seconds in **Settings** and select a backup for each channel before connecting. The app tests the backup before switching new connections. Existing transfers may need to be restarted. If neither profile responds during a session, the next check retries. A disconnected adapter or a changed adapter address stops the session.

**Domain rules.** Additional domains and their subdomains go through **Downloads** when an app sends the hostname to the **System** proxy. A numeric IP alone cannot match a domain rule.

## 4. If something fails

| Symptom | What to check |
| --- | --- |
| The app connects but a browser still uses its usual network | Set that browser’s SOCKS5 host and port. Check that the port matches the current card. |
| A profile has no response time | Check the selected adapter and run **Test all**. The HTTPS check endpoint must be reachable through the profile. |
| Speed is missing | Click **Speed test** on the channel. The transfer endpoint may be unavailable even if ordinary traffic works. |
| TUN is unavailable | Another tunnel or a busy default port can prevent startup. Use local proxy mode first. |
| Saved profiles cannot be opened | Use the Windows account that saved them. Saving is disabled when decryption fails. Preserve the file before troubleshooting. |

## Optional IPv4 tunnel

**TUN IPv4 is experimental.** Read the confirmation and approve elevation only if you intend to change Windows routing. The app checks the ports, HTTPS and DNS, then uses Wintun and temporary IPv4 routes. A failed tunnel check triggers rollback. Use **Stop** before closing.

IPv4 TCP and DNS are handled. Other UDP traffic, IPv6 and some Windows DNS requests can bypass the tunnel. There is no kill switch. Normal Windows routing can resume when the tunnel stops.

## Connections and local data

- Windows DPAPI protects saved profiles, subscription URLs and routing preferences in `%LOCALAPPDATA%\LevelFlight\profiles.dat`. The language is stored separately in `language.txt`. TUN extracts and checks the bundled Wintun library in the local `driver-014` folder.
- Import and refresh contact your subscription provider. Profile checks use `www.gstatic.com/generate_204`. A speed test requests 2,000,000 bytes from `speed.cloudflare.com` and may retry with 1 MiB from `proof.ovh.net`. These transfers use data.
- TUN forwards supported DNS queries over HTTPS to `cloudflare-dns.com`. Your chosen servers and external services receive the traffic needed to perform their functions. Local proxies listen on loopback and accept connections from other programs on the same PC.

Screenshots use simulated data. [Third-party notices](LICENSES.md)
