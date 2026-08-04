# n8n Handbooks

Self-hosted [n8n](https://n8n.io/) instance running locally via Docker Compose, exposed to the internet through a Cloudflare Tunnel — no router port forwarding required.

## Architecture

```mermaid
flowchart TB
    subgraph External["🌐 Internet"]
        GH["External services<br/>(GitHub, Stripe, Telegram...)"]
        User["Your browser<br/>(from anywhere)"]
    end

    subgraph CF["☁️ Cloudflare Edge Network"]
        CFTunnel["Cloudflare Tunnel Service<br/>n8n.yourdomain.com"]
    end

    subgraph Local["💻 Local Machine (laptop/PC) — Docker Compose"]
        direction TB
        subgraph DockerNet["Internal Docker network"]
            Cloudflared["Container: cloudflared<br/>opens OUTBOUND connection<br/>to Cloudflare"]
            N8N["Container: n8n<br/>port 5678"]
            PG[("Container: postgres<br/>stores workflows, credentials")]
        end
        Vol[("Volume: n8n_data<br/>(encryption key, logs)")]
    end

    GH -->|"Webhook HTTPS request"| CFTunnel
    User -->|"HTTPS request"| CFTunnel
    CFTunnel -.->|"Encrypted tunnel<br/>NO need to open router ports"| Cloudflared
    Cloudflared -->|"http://n8n:5678"| N8N
    N8N -->|"DB_TYPE=postgresdb"| PG
    N8N --- Vol

    style CF fill:#f38020,color:#fff,stroke:#f38020
    style Local fill:#16213e,color:#fff,stroke:#0f3460
    style External fill:#eaeaea,color:#111
```

### How it works

- **n8n** runs in a container and stores its workflows/credentials in **Postgres** instead of the default SQLite, so data survives container rebuilds.
- **cloudflared** opens an outbound-only connection to Cloudflare's edge network, so no inbound ports need to be opened on your router/firewall.
- Cloudflare routes requests for your configured public hostname (e.g. `n8n.yourdomain.com`) through the tunnel to the `n8n` container over the internal Docker network.
- External services (GitHub, Stripe, Telegram, etc.) can reach your n8n webhooks the same way your browser does — through the public domain.

## Requirements

What you need to set up this project, and what it costs:

| Requirement | Cost | Notes |
|---|---|---|
| A domain name | ~$2/year (e.g. via [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) or any registrar) | Needed so Cloudflare can route a public hostname (e.g. `n8n.yourdomain.com`) to your tunnel |
| [Docker](https://docs.docker.com/get-docker/) + Docker Compose | Free | Runs n8n, Postgres, and cloudflared locally |
| [Cloudflare](https://www.cloudflare.com/) account | Free | Used for DNS and the Zero Trust Tunnel |
| Cloudflare Tunnel | Free | No router port forwarding needed |
| A machine to host the stack (laptop/PC/server) | Already have it | Must stay powered on and connected for n8n to remain reachable |

Everything besides the domain is free — the ~$2 domain is the only unavoidable cost.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- A [Cloudflare](https://www.cloudflare.com/) account with a domain added
- A Cloudflare Tunnel created in Zero Trust with a Public Hostname pointing at `http://n8n:5678`

## Setup

1. Copy the example environment file and fill in your values:

   ```bash
   cp .env.example .env
   ```

2. Edit `.env`:

   | Variable | Description |
   |---|---|
   | `TIMEZONE` | Timezone used by n8n (e.g. `Asia/Ho_Chi_Minh`) |
   | `N8N_HOST` | Public domain configured in Cloudflare Tunnel (Public Hostname) |
   | `CLOUDFLARE_TUNNEL_TOKEN` | Token from Cloudflare Zero Trust > Networks > Tunnels > (your tunnel) > Configure |
   | `POSTGRES_USER` | Postgres username (internal to the Docker network) |
   | `POSTGRES_PASSWORD` | Postgres password — use a strong value |
   | `POSTGRES_DB` | Postgres database name |

3. Start the stack:

   ```bash
   docker compose up -d
   ```

4. Open `https://<N8N_HOST>` in your browser to access the n8n editor.

## Project structure

```
.
├── docker-compose.yaml   # n8n, Postgres, and cloudflared services
├── .env.example          # Template for environment variables
├── .env                  # Your local environment values (gitignored)
└── workflows/            # Exported n8n workflow JSON files
```

## Notes

- Port `5678` is only exposed for optional direct localhost access; it can be removed from `docker-compose.yaml` if you only ever access n8n through the tunnel.
- The `n8n_data` volume stores the n8n encryption key and logs — back it up if you need to migrate or restore the instance.
- Never commit `.env` — it's already excluded via `.gitignore`.
