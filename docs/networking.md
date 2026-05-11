# Networking Architecture

## External Access

Cloudflare Tunnel provides secure public ingress without port forwarding.

## Reverse Proxy

Traefik routes requests using Docker labels and subdomains.

## Authentication

Tinyauth provides centralized authentication middleware.

## Internal Networking

All services communicate through the shared Docker proxy network.
