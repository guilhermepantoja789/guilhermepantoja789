<h1 align="center">Guilherme Pantoja</h1>
<p align="center">
  <b>Software Engineer</b><br>
  Web Platforms · Distributed Systems · Containers &amp; Developer Tooling<br>
  Software Engineering @ UFAM
</p>

<p align="center">
  I build and operate software end-to-end — from web platforms and distributed back-office systems<br>
  to self-hosted Docker tooling, protocol implementations, and agentic, AI-assisted engineering workflows.
</p>

<p align="center">
  <a href="mailto:guilhermepantoja@icomp.ufam.edu.br"><img src="https://img.shields.io/badge/email-contact-111111?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/guilherme-pantoja-martins-8244802b3/"><img src="https://img.shields.io/badge/linkedin-connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

---

## Areas of focus

| Domain | Scope |
|---|---|
| **Web Platforms & Business Systems** | End-to-end web apps, multi-tenant SaaS, ERPs, real-time sync, native fiscal engines, and offline-first clients |
| **Containers, Self-Hosting & Dev Tooling** | Docker managers and telemetry TUIs, self-hosted deployments, reverse proxies, tunnels, and CLI automation |
| **Systems, Protocols & Security** | Networked servers (`RESP2`), authentication flows (`OIDC` / `OAuth 2.1`), concurrency, and web hardening tooling |
| **AI-Assisted & Agentic Engineering** | Agentic development workflows, MCP tool integrations, spec- and contract-driven iteration, and automated verification |

---

## Featured architecture

### Flow Sistemas — Distributed POS & Back-Office Ecosystem

Offline-first point-of-sale and cloud back-office platform designed as a multi-service, event-driven system.

- **Real-time operational hub** — high-throughput ingestion and sync API (REST + WebSocket), Redis coordination, and Kafka event publishing (`Go`)
- **Cloud back-office services** — 8 isolated domain microservices (multi-tenant auth, fiscal, finance, inventory, catalog, payments, automation, and core entities) sharing an internal core package behind Traefik (`Laravel / PHP 8.4`)
- **Multi-platform clients** — offline-first desktop app (`Tauri / Rust + Vue / TypeScript`), mobile app (`Flutter`), and web back-office (`Nuxt / TypeScript`)
- **Ops & environments** — containerized sandbox orchestration and deployment automation (`Docker · Python · Shell · HCL`)

---

## Open-source & personal projects

### Containers, Self-Hosting & Dev Tooling

| Project | Description | Technologies |
|---|---|---|
| [**chimera**](https://github.com/guilhermepantoja789/chimera) | Self-hosted Docker container manager with a Hub/Launchpad UI, local or **OIDC (PKCE)** auth, and full Compose, volumes, and networks operations | Go · Moby SDK · Next.js · TypeScript · SQLite |
| [**docker-tui**](https://github.com/guilhermepantoja789/docker-tui) | Lightweight terminal UI for Docker telemetry and container lifecycle; viewport-priority one-shot stats built to scale across large fleets | Go · Bubble Tea · Docker API |
| [**ankini**](https://github.com/guilhermepantoja789/ankini) | Remote **MCP** server with **OAuth 2.1 + Dynamic Client Registration** bridging headless Anki (`AnkiConnect`) to AI clients via Cloudflare Tunnel | Python · FastMCP · OAuth 2.1 · Docker |
| [**terminal-toolkit**](https://github.com/guilhermepantoja789/terminal-toolkit) | Portable Linux/macOS CLI setup and shell workflow utilities, including a live GitHub Actions terminal dashboard | Shell · Lua |

```bash
go install github.com/guilhermepantoja789/docker-tui/cmd/docker-tui@latest
```

### Web Platforms & Business Systems

| Project | Description | Technologies |
|---|---|---|
| [**apnutri**](https://github.com/guilhermepantoja789/apnutri) | Offline-first clinical nutrition platform & PWA featuring **grounded AI meal planning** (LGPD PII stripping, allergy guards), **BLE** bioimpedance scale integration, unified PWA/WhatsApp flow automation, and `AES-256-GCM` hardened self-hosting | Next.js 15 · TypeScript · Prisma · PostgreSQL · BullMQ · Docker |
| [**g2mfiscal**](https://github.com/guilhermepantoja789/g2mfiscal) | Multi-company fiscal SaaS & light ERP featuring a **native NFC-e engine** built from scratch in PHP, national NFS-e issuance, XML NF-e import, A1 certificates, inventory, and finance | Laravel 12 · PHP · Blade · Alpine.js · Queues |
| [**obras_construtec**](https://github.com/guilhermepantoja789/obras_construtec) | Construction site diary and document control PWA deployed with Nginx, PHP-FPM, queue workers, and Cloudflare Tunnel | Laravel 13 · Docker · Cloudflare Tunnel |
| [**visor_financeiro**](https://github.com/guilhermepantoja789/visor_financeiro) | Personal finance, bank accounts, and investments tracker | Laravel · PHP · Blade |

### Systems, Protocols & Security

| Project | Description | Technologies |
|---|---|---|
| [**mini-redis**](https://github.com/guilhermepantoja789/mini-redis) | In-memory key-value server implementing **RESP2** (`redis-cli` compatible), active TTL eviction, and AOF persistence with `BGREWRITEAOF` | Go · TCP · RESP2 |
| [**app-hardener**](https://github.com/guilhermepantoja789/app-hardener) | Web security posture & hardening assistant with structured control checklists, passive HTTP security-header inspection, and severity-tracked findings | Go · SQLite · React · TypeScript · Docker |

---

## Toolbox

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka" />
</p>

<details>
<summary>More technologies I work with</summary>

Next.js · React · Vue / Nuxt · Tailwind CSS · Alpine.js · Blade · Prisma · BullMQ · Rust / Tauri · Flutter · Python · SQLite · Bubble Tea · MCP · OAuth 2.1 / OIDC · Traefik · Caddy · Nginx · Cloudflare Tunnels · GitHub Actions

</details>

---

## Stats

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=guilhermepantoja789&show_icons=true&theme=transparent&hide_border=true&title_color=00ADD8&icon_color=00ADD8&text_color=c9d1d9&bg_color=00000000" height="165" alt="GitHub stats" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=guilhermepantoja789&layout=compact&theme=transparent&hide_border=true&title_color=00ADD8&text_color=c9d1d9&bg_color=00000000" height="165" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=guilhermepantoja789&theme=dark&hide_border=true&ring=00ADD8&fire=00ADD8&currStreakLabel=00ADD8" height="150" alt="GitHub streak" />
</p>

---

<p align="center">
  <i>I prefer code that compiles, passes the race detector, and ships with a clear contract.</i><br>
  <a href="mailto:guilhermepantoja@icomp.ufam.edu.br">guilhermepantoja@icomp.ufam.edu.br</a>
</p>
