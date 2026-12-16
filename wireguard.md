# WireGuard: remote access VPN

[Back to home](index.md)

## What it does

WireGuard gives my devices an encrypted tunnel into my home network. Away from home, I can reach the Pi-hole dashboard and the router, and my DNS lookups are still filtered.

## Why a VPN

I set up WireGuard for two reasons:

1. **To get past carrier DNS on Android**, so my phone's lookups go through Pi-hole.
2. **To reach my server from anywhere**, so I can block ads wherever I am.

It also means the Pi-hole dashboard does not have to be exposed to the internet.

## Setup

Installed directly on Ubuntu and configured by hand, with no web interface.

1. Generated a key pair for the server and for each device.
2. Wrote the server config (`wg0.conf`) and a config for each device.
3. Gave each device its own address on a separate VPN subnet (`10.x.x.x`).
4. Added `iptables` rules to forward and NAT the VPN traffic.
5. Forwarded UDP port 51820 on the router to the server.
6. Added phones using QR codes.

## Problem: connected, but no browsing

**Symptom:** the handshake succeeded, but websites would not load.

**Diagnosis:** checked the NAT and `FORWARD` chains with `iptables -L -n -v`. Docker had set the `FORWARD` policy to drop.

**Fix:**
- Added `FORWARD` rules for traffic in both directions: from the VPN (`-i wg0`) and back to it (`-o wg0`). Without the second, replies can be dropped.
- Set Pi-hole to accept DNS requests from the VPN subnet.

**Lesson:** a successful connection does not mean traffic is being routed. Check DNS and forwarding separately.
