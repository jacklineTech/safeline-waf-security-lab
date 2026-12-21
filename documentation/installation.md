# SafeLine Installation Guide

## Environment
- OS: Kali Linux Rolling 2026.3
- SafeLine: 9.4.7
- Docker: 28.5.2
- Docker Compose: 2.40.3-3

## Installation
SafeLine was installed using its official installation script.

Installation directory: /data/safeline

The management dashboard was accessed at:
https://127.0.0.1:9443

## Container Verification

Command:

sudo docker compose -f /data/safeline/docker-compose.yaml ps

The deployment included the SafeLine management, detector, database and Tengine services.

## Installation Challenge

The initial image registry timed out. The installer automatically switched image sources and successfully downloaded all 79 image layers.

## Security
Never publish the .env file, credentials, tokens or private keys.
