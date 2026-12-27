<p align="center">
  <img src="./banner.svg" alt="DavOPN: a small VPN, built to learn how VPNs work" width="100%">
</p>

DavOPN carries IP packets inside UDP, between your devices and a Linux server that you run.
The server and the desktop client are written in Go, and the Android app in Kotlin.

> [!WARNING]
> **Nothing is encrypted.** Anyone on the path can read the packets and the secrets.
> This is a toy for learning, not for privacy.

## Projects

| Repository | What it is | Runs on |
| --- | --- | --- |
| [**server**](https://github.com/davopn/server) | The VPN server, and `cvpn-admin` to add clients and see who's connected | Linux |
| [**client-desktop**](https://github.com/davopn/client-desktop) | The command-line client | Linux, macOS, Windows (not tested on a real machine yet) |
| [**android**](https://github.com/davopn/android) | The app, in English and Farsi | Android 8 or newer |

## How it works

<p align="center">
  <img src="./how-it-works.svg" alt="Two clients connect to the server over UDP, and the server forwards their traffic to the internet. Desktop clients can also connect directly to each other." width="800">
</p>

1. A client says hello with its ID and secret, and the server gives it a tunnel IP.
2. The client wraps each IP packet in a UDP datagram and sends it to the server.
3. The server unwraps the packet and sends it to the internet. Replies come back the same way.

## What it can do

- **Reach your other devices.** Clients can talk to each other by tunnel IP. Desktop clients try to
  connect directly, with UDP hole punching, and use the server when that fails.
- **Use someone else's internet.** Ask another client to be your way out. They're asked first, and
  can stop it at any time.
- **Choose what goes through.** Pick routes on desktop, or keep chosen sites outside the VPN on Android.
- **Slow a client down.** Limit the speed of any client from the server's config.
