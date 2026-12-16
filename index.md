# Home Lab

A self-hosted server built on a repurposed laptop, used to learn networking, Linux administration and troubleshooting by running real services at home.

![Network diagram](network-diagram.svg)

## What it does

| Service | Purpose | Status |
|---|---|---|
| Pi-hole | Network-wide DNS filtering and DHCP (assigns IP addresses) | Running |
| WireGuard | Encrypted remote access to the home network | Running |
| Wazuh | Security monitoring (SIEM) | Installed, early stage |

## Hardware and system

- Repurposed HP laptop (4 cores)
- 16 GB RAM (upgraded) and a solid-state drive (swapped in after hardware diagnostics)
- Ubuntu Server
- Docker for containerized services

## How the pieces fit together

- **At home:** Pi-hole hands out IP addresses over DHCP. Devices send DNS queries to Pi-hole, which blocks listed ad and tracker domains and forwards the rest.
- **Away from home:** a device connects through WireGuard. The router forwards UDP port 51820 to the server, and traffic goes through the encrypted tunnel, so Pi-hole filtering still applies.
- **Remote administration:** over the tunnel, I can reach the Pi-hole dashboard and the router as if I were at home.

## Read more

- [Pi-hole: DNS filtering and DHCP](pihole.md)
- [WireGuard: remote access VPN](wireguard.md)
