# Flutter Proxy

## Goal

Flutter Proxy turns an Android phone into a portable network gateway that shares its cellular internet connection with nearby devices over Wi-Fi. It is built for setups such as a car head unit or a Raspberry Pi dongle that has no direct internet route and needs the phone as its upstream. The app runs HTTP, SOCKS5, and DNS proxies on the phone while companion scripts configure a WirelessAndroidAutoDongle to route traffic to it.

## Existing Features

- HTTP proxy with plain HTTP forwarding plus HTTPS `CONNECT` tunneling.

- SOCKS5 proxy supporting IPv4, IPv6, and domain-name targets.

- DNS forwarding proxy that sends queries to a configurable upstream server.

- WebSocket upgrade tunneling through the HTTP proxy.

- Configurable HTTP, SOCKS5, and DNS ports with defaults 8080, 1080, and 5353.

- Start and stop control with status card that shows the phone's Wi-Fi IP and ports and copies the address to the clipboard.

- Live request log with method tags (GET, POST, CONNECT, WS, SOCKS, DNS, ERROR), status codes, and timestamps.

- Bandwidth statistics grouped by client IP address with a sortable usage sheet.

- Foreground service task handler so proxy sockets keep running when the app is in the background.

- Android cellular network binding so upstream sockets use mobile data while proxy listeners stay reachable on Wi-Fi.

- Wakelock and Wi-Fi lock support to keep the hotspot path alive while serving.

- Dongle control client that asks the dongle's `shutdownd` service to power off cleanly instead of cutting SD card writes.

- Dongle installer and boot patch scripts that add hostapd, dnsmasq, tinyproxy, WPAD/PAC auto-configuration, and a safe watchdog to the Pi Zero image.

- Flutter widget test for the main screen and Android and iOS project scaffolding.

## Next Steps

- **Client access control** — Add passphrase or allowlist controls and optional authentication for HTTP and SOCKS5 so strangers on the same network cannot use the phone's data.

- **Dongle setup wizard** — Turn the shell scripts into a guided flow in the app that detects the dongle, installs provisioning files, and shows connection health and PAC status.

- **Persistent history and reports** — Store request and bandwidth history on the device and export daily CSV or JSON reports so users can track data usage per client.

- **Data usage alerts and limits** — Let users set monthly or per-device quotas and show notifications before the cellular plan runs out.

- **Rule-based filtering** — Add blocklists, ad blocking, and domain allowlists that apply to every connected device.

- **HTTPS inspection option** — Provide an opt-in certificate-based inspection mode for debugging apps and head units that need header visibility.

- **Android home screen and quick settings tile** — Add a quick settings toggle and widget so the proxy can start and stop without opening the full app.

- **Cross-platform support and CI** — Expand cellular binding support beyond Android where possible and add automated builds and tests for the Flutter app and dongle scripts.
