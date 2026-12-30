# Level Flight for Windows

**[Download LevelFlight.exe](https://github.com/avardgcz727-netizen/level-flight-windows/releases/download/v1.0.0/LevelFlight.exe)**　·　[Русский](README.ru.md)　·　[Quick start](GUIDE.md)　·　[Android edition](https://github.com/avardgcz727-netizen/level-flight/releases/tag/v1.0.0)

One connection for a browser, another for a large download. Level Flight runs two local proxies side by side. Give each a profile, choose Wi-Fi or Ethernet for each route, and watch their traffic separately. Both routes can use the same adapter.

![Level Flight in English showing separate System and Downloads routes, profiles, speed and transfer graphs](routes-en.png)

*Offline demonstration with sample profiles and simulated measurements.*

## Try it with two apps

1. Open **LevelFlight.exe** on a Windows x64 PC. Choose **Import** and add your own profiles or HTTPS subscription.
2. In **Routes**, choose **Auto-select** or assign a profile to each channel. Leave **TUN IPv4** off and click **Start proxy**.
3. In your browser’s proxy settings, use SOCKS5 at `127.0.0.1` with the **System** port. In your download app, use the **Downloads** port. Use the actual numbers on the cards.

| Channel | Usual local port | Example use |
| --- | ---: | --- |
| System | `2080` | Browser traffic over Wi-Fi |
| Downloads | `12081` | Large transfers over Ethernet |

**System** is a channel name. Local proxy mode only carries traffic from applications you configure. It does not change Windows proxy settings.

## Check the connection

**Test all** compares HTTPS response times. **Speed test** measures a short transfer on the selected channel. The graph shows current incoming traffic in MiB/s. The test result is reported separately in Mbps.

Set a backup profile in **Settings** to let new connections move to it if a route stops responding. [See the settings screen](settings-en.png) or [read the guide](GUIDE.md) for supported formats, privacy and troubleshooting.

> [!WARNING]
> **Experimental IPv4 tunnel** requires administrator approval and changes Windows routes. It handles IPv4 TCP and DNS only. Other UDP traffic, IPv6 and some DNS queries can bypass it. There is no kill switch.

## Release 1.0.0

- Single Windows x64 executable with an English and Russian interface. No server access or subscriptions are included.
- The executable is unsigned. Compare its SHA-256 with [the published checksum](SHA256SUMS.txt) before running it.
- [Release notes](https://github.com/avardgcz727-netizen/level-flight-windows/releases/tag/v1.0.0) · [Component licenses](LICENSES.md) · [Downloads and privacy](GUIDE.md#connections-and-local-data)

This repository contains documentation, screenshots and notices. The application source is private. Please share the [official release link](https://github.com/avardgcz727-netizen/level-flight-windows/releases/tag/v1.0.0) when recommending the app.
