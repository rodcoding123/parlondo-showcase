# Parlondo — invite-only creator community platform

> **Showcase repository.** The source code is private; this page documents what the platform does and how it is built.
> Built by [Rodrigo Specter](https://github.com/rodcoding123).

Parlondo is a private, invite-only, Reddit-style community platform for adults, with a full creator economy: subscriptions, pay-per-view posts, tips, a wallet backed by an append-only ledger, moderation tooling and age and creator verification. It was designed, built and deployed in about **five weeks**.

---

## At a glance

| | |
|---|---|
| **Build time** | ~5 weeks to a production-grade beta |
| **Commits** | 1,600+ |
| **Test files** | 440+ |
| **Database** | 60k+ lines of migrations and schema |
| **Hosting** | Self-hosted on a dedicated server, blue/green rolling deploys |

---

## Features

### Community
- Communities with rules, moderators, reports, removals, locks and bans
- Feed with image galleries and video posts processed by a **media pipeline** (thumbnails, transcoding, automated SFW/NSFW classification)
- Threaded comments, `u/name` mentions, direct chat with media
- Notifications for replies, mentions, messages, tips, unlocks, subscriptions and moderation actions
- Post **insights**: views by country over time

### Creator economy
- Wallet with **append-only, double-entry style ledger** (database triggers prevent tampering)
- Subscriptions, **pay-per-view** unlocks and tips
- Pluggable payment and verification providers with signed webhooks
- Creator earnings dashboard

### Trust and safety
- **Age and creator verification** flow
- Escalation of grave reports to site admins
- Admin review tooling that bypasses paywalls for moderation only, by design

---

## Architecture

```mermaid
flowchart LR
    U["Browser"] --> CF["Cloudflare (proxied)"] --> NG["nginx<br/>trusts Cloudflare ranges only"]
    NG --> A["App instance A"]
    NG --> B["App instance B"]
    A & B --> SB["Self-hosted Supabase<br/>Postgres · Auth · Storage"]
    W["Worker<br/>media processing · jobs"] --> SB
    U -- "uploads (DNS only, large files)" --> API["Supabase gateway<br/>/auth and /storage only"]
    API --> SB
```

- **Nuxt 4 + Nitro** application running as two instances behind nginx for zero-downtime rolling restarts
- **Self-hosted Supabase** (official Docker setup) with every port bound to localhost and only auth and storage exposed
- **Release-based deploys**: one directory per commit, environment generation, image builds, a database backup before every deploy, migrations, nginx reload, rolling restart and one-command rollback
- **Nightly verified backups** (pg_dump plus storage snapshots) and health monitoring with alerts
- **Migration discipline**: versioned migrations, drift checks, lint, and concurrent index builds on large tables
- **Realistic staging data**: a seeding system that generates a living community (153 users, 25 communities, months of activity with day/night rhythm) through the real app pipelines, and wipes it safely

---

## Tech stack

| Layer | Technology |
|---|---|
| App | Nuxt 4, Nitro, Vue 3 |
| Data | Supabase (self-hosted): Postgres, Auth, Storage |
| Media | sharp, ffmpeg, worker queue, content classifier |
| Infra | Docker Compose, nginx, Cloudflare, Let's Encrypt, systemd |
| Quality | Vitest (unit, DB and ops suites) |

---

## What this project shows

- Shipping a complex, money-handling, trust-and-safety-heavy product in weeks
- Owning the whole stack, including self-hosted infrastructure, backups and operations
- Financial correctness (ledger design) and safe deploy practices

---

New projects go through **[Outfight](https://outfight.studio)**: [outfight.studio](https://outfight.studio) · rod@outfight.studio
