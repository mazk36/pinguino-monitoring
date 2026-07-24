# Pinguino

**Multi-tenant SaaS for remote refrigeration & temperature monitoring — from closed-vendor instruments to a real-time cloud dashboard.**

> 📖 **Showcase repository.** This documents a real, privately-hosted production system that serves a live client, so the source code is kept private. This page presents the architecture and the engineering decisions behind it — happy to walk through the code on request.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/React-JSX-61DAFB?logo=react&logoColor=black)
![C#](https://img.shields.io/badge/C%23-.NET%204.7.2-512BD4?logo=dotnet&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-backend-000000?logo=flask&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres%20%2F%20SQLite-persistence-336791?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

Pinguino is a real-world, multi-tenant SaaS platform for monitoring the temperature of refrigeration equipment remotely. On-site temperature instruments (Full Gauge controllers) are only reachable through **Sitrad Pro**, a closed-source Windows application that exposes readings over an undocumented WCF binding. Pinguino bridges that gap: a small on-site **plant agent** reads the instruments through a purpose-built **.NET proxy**, ships the readings to a **Flask cloud backend** over an HMAC-signed, replay-protected ingestion protocol, and serves a live **React dashboard** with hysteresis-based alerting via email and WhatsApp.

The interesting part is the engineering split. The agent that runs inside a client's facility is deliberately "dumb" and dependency-free (standard library only, so it drops onto any Windows PC), while every piece of business logic — sensor classification, alert evaluation, multi-tenant access control, persistence — lives in the cloud. It is a pragmatic IoT ingestion design built by reverse-engineering a vendor system that offered no official API.

---

## Features

- **Edge-to-cloud ingestion split** — an on-site collector agent handles transport only; all business logic lives server-side. The agent is standard-library-only so it is trivially portable to any plant PC.
- **Signed, replay-protected protocol** — every reading envelope is signed with **HMAC-SHA256 over timestamp + nonce + body**, verified with clock-skew tolerance, a server-side nonce table (anti-replay), and constant-time comparison.
- **Offline resilience** — when the network drops, readings are buffered in a local **SQLite spool (`outbox`)** and replayed on reconnect with bounded retention, so history is never lost.
- **Closed-vendor interop** — a ~160-line **.NET reflection proxy** loads the vendor's own DLLs to speak its WCF `CustomBinding` (GZip + binary encoder + HTTP Basic with an MD5-hashed password) and emits readings as JSON on stdout — the pragmatic result after pure-Python approaches failed.
- **Dual-dialect persistence** — one data-access interface transparently backs **SQLite** (local dev) or **Postgres / Supabase** (cloud, via the transaction pooler) with no changes to calling code.
- **Multi-tenant auth** — opaque-token sessions and three roles (`super_admin` / `admin` / `operador`) scoped by company and plant.
- **Hysteresis alerting** — a hardened background polling loop (guarded by `try/except` + watchdog) evaluates temperature thresholds with hysteresis to avoid alert flapping, and dispatches notifications by **email (SMTP)** and **WhatsApp (Evolution API)**.
- **Security-conscious defaults** — the server refuses to boot in production without a `SECRET_KEY`, the ingestion webhook is fail-closed without a shared secret, and stored agent credentials are **encrypted at rest** with a key derived from `SECRET_KEY`.
- **Buildless React frontend** — a JSX single-page app transpiled in-browser (Babel), with a custom non-blocking dialog/toast system so native modals never stall the live temperature polling loop.

---

## Architecture

Pinguino is a three-tier system where a single codebase plays two roles — **plant edge** and **cloud** — selected by configuration.

```mermaid
flowchart LR
    subgraph Plant["Plant Edge (on-site Windows PC)"]
        SIT["Sitrad Pro<br/>(closed vendor software)"]
        CS[".NET WCF Proxy<br/>cliente_sitrad.cs"]
        AG["Plant Agent<br/>agente_planta.py"]
        SP[("SQLite spool<br/>(offline outbox)")]
        SIT -->|WCF CustomBinding| CS
        CS -->|JSON stdout| AG
        AG <-->|buffer / replay| SP
    end

    subgraph Cloud["Cloud Backend"]
        API["Flask API<br/>servidor.py"]
        PER["Dual-dialect persistence<br/>persistencia.py"]
        ALERT["Alert engine<br/>(hysteresis + watchdog)"]
        DB[("Postgres / Supabase")]
        API --> PER --> DB
        API --> ALERT
    end

    subgraph Clients["Notifications & UI"]
        WEB["React SPA (buildless)"]
        MAIL["Email (SMTP)"]
        WA["WhatsApp (Evolution API)"]
    end

    AG -->|HMAC-signed<br/>ingestion protocol| API
    API --> WEB
    ALERT --> MAIL
    ALERT --> WA
```

**1. Plant edge.** The `.NET` proxy reflection-loads the vendor DLLs and prints instrument readings as JSON. A Python wrapper shells out to it; the agent wraps raw readings in a canonical envelope, signs them, and POSTs to the cloud (~2 s live cadence, ~60 s history cadence). Unsent readings are spooled locally and replayed on reconnect.

**2. Cloud backend.** A Flask application verifies the signed envelope (skew + nonce checks), classifies sensors, persists through the dual-dialect data layer, runs the hysteresis alert loop in a watchdog-guarded background thread, and serves both the dashboard and a JSON API. Stored agent credentials are encrypted at rest.

**3. Frontend.** A React SPA (floorplan editor, charts, admin/reports/zone pages) with no build step — JSX is transpiled in the browser and modules are attached to `window`.

**Deployment.** Containerized with Docker and continuously deployed to a VPS on push; cloud persistence runs on managed Postgres.

---

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| Edge agent | Python (standard library only), SQLite spool |
| Vendor interop | C# / .NET 4.7.2 console proxy, WCF `CustomBinding` |
| Backend | Python, Flask, HMAC-SHA256 ingestion protocol |
| Persistence | SQLite (local) · Postgres / Supabase (cloud) |
| Frontend | React (JSX), in-browser Babel, HTML/CSS |
| Notifications | SMTP email, WhatsApp via Evolution API |
| Infra | Docker, CI/CD auto-deploy to VPS |

---

## Getting Started

> The stack has two runnable roles: the **cloud backend** and the **plant agent**. They use separate dependency files.

### Prerequisites

- Python 3.11+
- (Cloud) A Postgres/Supabase database, or nothing extra to run against local SQLite
- (Plant edge only) Windows with the vendor Sitrad software installed, plus the .NET Framework, to build the C# proxy

### 1. Cloud backend

```bash
# install
pip install -r requirements_cloud.txt   # or requirements.txt

# a SECRET_KEY is mandatory in production (fail-fast if unset)
export SECRET_KEY="your-strong-random-key"

# run
./start.sh          # Linux / macOS
start.bat           # Windows
```

The backend serves the dashboard and JSON API. Without a database URL configured it falls back to a local SQLite database, which is the fastest way to explore it.

### 2. Plant agent (on-site)

```bash
pip install -r requirements_agente.txt
start_agente.bat    # Windows (where the vendor software runs)
```

Copy `start_agente.local.bat.example` to your own local batch file and fill in the agent's configuration.

### 3. C# Sitrad proxy (plant edge only)

The proxy in `cs_proxy/cliente_sitrad.cs` is compiled against the vendor DLLs and invoked by the Python agent. Build it with the .NET Framework toolchain (`csc`/MSBuild) on the plant PC where Sitrad is installed.

### 4. WhatsApp notifications (optional)

An Evolution API service definition is provided under `evolution/`:

```bash
cp evolution/.env.example evolution/.env   # fill in your values
docker compose -f evolution/docker-compose.yml up -d
```

---

## Project Structure

```
Pinguino/
├── servidor.py             # Flask cloud backend: API, ingestion, dashboard
├── agente_planta.py        # On-site collector agent (stdlib-only)
├── protocolo.py            # HMAC-signed, anti-replay envelope protocol
├── persistencia.py         # Dual-dialect data layer (SQLite / Postgres)
├── auth.py                 # Opaque-token sessions, 3 roles, multi-tenant scope
├── cred_cripto.py          # Encryption of stored agent credentials
├── cliente_sitrad.py       # Python wrapper that shells out to the C# proxy
├── mailer.py               # Email notifications (SMTP)
├── whatsapp_notifier.py    # WhatsApp notifications (Evolution API)
├── cs_proxy/
│   └── cliente_sitrad.cs   # .NET WCF reflection proxy for the vendor system
├── static/js/pinguino/     # Buildless React SPA (JSX + in-browser Babel)
├── static/css/ · static/img/
├── templates/
├── evolution/              # Evolution API (WhatsApp) docker-compose + env example
├── tests/                  # test_protocolo, test_ingest, test_cred, ...
├── requirements.txt · requirements_cloud.txt · requirements_agente.txt
└── Dockerfile
```

---

## Tests

The core security and ingestion logic is covered by a real test suite — the signed protocol, ingestion path, credential encryption, agent behavior, and state handling:

```bash
./run_tests.sh
# or directly:
python -m pytest test_protocolo.py test_ingest.py test_cred.py test_agente.py test_estado.py
```

---

## Honest Context

- **Solo, real-world build.** Pinguino was designed and built end-to-end by one developer for an actual refrigeration-monitoring use case — not a course assignment.
- **Language.** Identifiers, comments, and logs are written in Spanish (the developer's first language). Comments are thorough and explain the *why* behind design choices.
- **Known trade-offs.** The two largest modules (backend and persistence layer) are monoliths that would benefit from being split, and the frontend deliberately avoids a Node build toolchain (in-browser transpilation) — a pragmatic choice for this project rather than a production frontend pipeline.

---

## Related Projects

Part of a portfolio of engineering projects:

- [minipython-interpreter](https://github.com/mazk36/minipython-interpreter) — a Python-subset interpreter
- [os-simulator](https://github.com/mazk36/os-simulator) — an operating-system concepts simulator
- [advanced-algorithms](https://github.com/mazk36/advanced-algorithms) — algorithm implementations and studies
- **Pinguino** — this project

---

## License

Released under the MIT License.

---

**Author:** Marcelo Jáuregui — [github.com/mazk36](https://github.com/mazk36)
