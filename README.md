# DARWIS Taka - Self-Hosted Deployment

[![Docker Hub](https://img.shields.io/docker/v/cysecurity/darwis-taka?label=Docker%20Hub&logo=docker)](https://hub.docker.com/r/cysecurity/darwis-taka)
[![Docs](https://img.shields.io/badge/docs-cspf--founder.github.io-blue)](https://cspf-founder.github.io/taka-docker/)

DARWIS Taka is a fast, modular web vulnerability scanner built in Rust. It
combines a rule-based detection engine with optional AI-assisted verification,
an intelligent crawler, and a web UI for managing scans and reviewing results.

This repository contains the Docker Compose deployment for running Taka in a
single container on your own infrastructure.

**Full documentation**: <https://cspf-founder.github.io/taka-docker/>

### Highlights

- **Broad vulnerability coverage** - detects SQL injection, XSS, SSRF, LFI,
  command injection, XXE, SSTI, open redirects, CORS and CSRF issues,
  insecure headers and cookies, cache poisoning, request smuggling, GraphQL
  flaws, and more.
- **AI-assisted verification** - pluggable LLM backends (Anthropic, OpenAI,
  Gemini, Groq, or a local Ollama model) review the evidence behind each
  finding to cut down on false positives, and can optionally suggest
  additional payloads to confirm a vulnerability.
- **Intelligent crawler** - scope-aware crawling with `robots.txt` and
  sitemap support; optional headless Chromium crawl for JavaScript-rendered
  applications.
- **Reports** - downloadable HTML and JSON reports for each scan.
- **Web UI** - run and monitor scans, configure AI verification, inspect raw
  HTTP traffic, and browse findings from a browser.

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v2
- 2 GB RAM minimum (4 GB recommended when using the browser-based crawler)
- 2 GB disk space for the image and scan data

## Quick Start

1. **Clone this repository**

   ```bash
   git clone https://github.com/CSPF-Founder/taka-docker.git
   cd taka-docker
   ```

2. **Start Taka**

   ```bash
   docker compose up -d
   ```

3. **Open the web UI**

   Visit [http://localhost:7331](http://localhost:7331) in your browser.

Defaults work out of the box. To override any setting, create a `.env` file
next to `docker-compose.yml` - `docker compose` picks it up automatically.

> Taka serves plain HTTP and has no built-in authentication. Do not expose it
> to the public internet. For remote access, bind it to a private network and
> place it behind a reverse proxy (nginx, Caddy, Traefik) that provides TLS
> and authentication.

## AI Verification

AI-assisted verification is optional - the scanner runs all rule-based
detections without it. To enable it:

1. Open the panel at [http://localhost:7331](http://localhost:7331) and go to
   **Settings**.
2. Select your provider (Anthropic, OpenAI, Gemini, Groq, or Ollama) and paste
   in the API key. Primarily tested with Anthropic Claude.
3. When starting a scan, enable **AI verification** in the scan configuration.

## Data Persistence

All scan data lives in a Docker named volume:

- `taka_data` - mounted at `/data` in the container, holds `taka.db` (SQLite)
  and any generated reports

To use a bind mount instead (so scan data sits in a host directory you can
browse directly), replace the `volumes:` section in `docker-compose.yml`:

```yaml
volumes:
  - ./data:/data
```

## Updating

```bash
docker compose pull
docker compose up -d
```

## Stopping

```bash
docker compose down
```

To remove all scan data (destructive):

```bash
docker compose down -v
```

## Troubleshooting

**Check logs:**

```bash
docker compose logs -f taka
```

**Check service status:**

```bash
docker compose ps
```

**Web UI not loading:** confirm the container is running (`docker compose ps`)
and that `TAKA_PORT` in `.env` is not already in use on the host.

**Crawler missing JavaScript-rendered pages:** the image bundles Chromium for
this. If headless Chromium fails to launch, ensure the host has at least 2 GB
of free RAM and that your kernel allows user namespaces (most modern Linux
distros do by default).

**AI verification errors:** confirm the API key is saved under **Settings**
in the web panel and that the selected provider matches the key.
