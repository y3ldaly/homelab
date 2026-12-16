# Pi-hole: DNS filtering and DHCP

[Back to home](index.md)

## What it does

- **DNS filtering:** devices ask Pi-hole to look up domain names. It blocks domains on its blocklists and forwards the rest.
- **DHCP:** Pi-hole gives devices their IP addresses and tells them which DNS server to use.

## Dashboard
Pi-hole dashboard
Over the 24 hours shown: 37,829 DNS queries from 25 active clients, with 32.7% blocked.

<img width="1456" height="815" alt="image" src="https://github.com/user-attachments/assets/8a1bc137-a244-4ce3-9121-67899a6dff3d" />

## Why Pi-hole handles DHCP

I had Pi-hole handle DHCP so every device is automatically told to use it for DNS. That lets me filter domains centrally and see which device is looking up what. It sees DNS lookups only, not all network traffic.

## Setup

1. Installed Pi-hole on Ubuntu Server, running in Docker.
2. Resolved a port 53 conflict with `systemd-resolved`.
3. Configured DHCP with an address range for home devices.
4. Confirmed with `ss -tulpn` that only Pi-hole was listening on port 53.
5. Added blocklists through the web dashboard.

## Problems and lessons

### Port 53 was already in use
DNS uses port 53, and Ubuntu's own `systemd-resolved` service was holding it. I disabled it and its sockets, then pointed the server at an outside DNS resolver so it could still look up names.

### Turning off router DHCP too early
I turned off DHCP on the router before it was enabled in Pi-hole, so a laptop that released its address could not get a new one. Enabling DHCP in Pi-hole fixed it. Lesson: have the replacement running before switching off the old service.

### Android could bypass Pi-hole
Android and Chrome can use their own DNS, such as DNS over HTTPS, and skip the network's DNS server. My workaround is to connect to the VPN, even at home, so lookups go through Pi-hole.
