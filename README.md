# Homelab Infrastructure

Production-style self-hosted homelab running on Debian with Docker.

## Stack

- Traefik
- Cloudflare Tunnel
- Tinyauth
- Homepage
- Syncthing
- Filebrowser
- Pingvin Share
- Netdata
- Portainer

## Features

- Reverse proxy architecture
- Centralized authentication
- Remote access via Cloudflare Tunnel
- Tailscale SSH
- Automatic container startup
- Off-machine backup replication
- Dockerized infrastructure

## Architecture

Internet
↓
Cloudflare Tunnel
↓
Traefik
↓
Tinyauth
↓
Services

## Future Improvements

- Grafana + Loki
- Jellyfin
- Automated snapshots
- Hardware migration
