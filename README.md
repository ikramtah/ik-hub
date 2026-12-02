# ik-hub

IT platform for a small business (German "KMU"): helpdesk ticketing, network infrastructure,
automation and monitoring.

## Technologies
Docker, FastAPI, PostgreSQL, WordPress, n8n, Telegram Bot, pfSense, Cisco Packet Tracer, GitHub Actions

## Goals
- Design and configure a segmented company network (VLANs, firewall, VPN)
- Build a REST API with authentication and user roles
- Host a WordPress website connected to the API
- Automate notifications with n8n and Telegram
- Monitor the infrastructure

## Constraints
The project is 100% free and needs no credit card. Everything runs locally with Docker.
Cloud deployment uses a free tier without a card (for example Render).

## Project structure
| Folder | Content |
|---|---|
| `network/` | Packet Tracer file, addressing plan, device configurations |
| `backend/` | REST API (coming soon) |
| `wordpress/` | Website (coming soon) |
| `automation/` | n8n workflows (coming soon) |
| `monitoring/` | Monitoring setup (coming soon) |
| `docs/` | Project journal and documentation |

## Status
Work in progress. See [docs/journal.md](docs/journal.md) for the project log.