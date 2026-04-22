# Quick Start

Run DARWIS Taka on your own host using Docker Compose.

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v2
- 2 GB RAM minimum (4 GB recommended when using the browser-based crawler)
- 2 GB disk space for the image and scan data

## 1. Clone the repository

```bash
git clone https://github.com/CSPF-Founder/taka-docker.git
cd taka-docker
```

## 2. Start Taka

```bash
docker compose up -d
```

Docker pulls the `cysecurity/darwis-taka:latest` image and starts the container. The first run also creates the `taka_data` named volume that holds the SQLite database (all scans, findings, and saved API keys live inside it).

## 3. Open the Web UI

Visit [http://localhost:7331](http://localhost:7331) in your browser.

![DARWIS Taka New Scan screen](./images/new-scan.png)

Defaults work out of the box. The left navigation has four sections: **Dashboard**, **Scans**, **Rules**, and **Settings**.

## 4. Run your first scan

1. Click **Scans → New Scan**.
2. Enter a target URL in **Target URL** (for example, a local test application).
3. Leave **AI Verification** off for now. You can enable it later from [Settings](./web/settings.md).
4. Click **Start Scan** at the bottom of the form.

Taka crawls the target, runs each rule against discovered URLs, and streams live results to the scan detail page.

## 5. Review results

Once the scan completes, open it to see the findings table, keyed by rule and colour-coded by severity.

![Scan results with the vulnerabilities table grouped by rule](./images/scan-detail.png)

Clicking a rule with a single match opens its **Finding Detail** page, which shows endpoint, parameter, evidence, CWE/CVSS/OWASP classification, remediation, and a reproducing `curl` command. The scan detail page has **JSON** and **HTML** buttons to export the whole scan.

## Common Next Steps

| Task | Where to go |
|------|-------------|
| Change the exposed port, timezone, etc. | [Configuration](./configuration.md) |
| Enable AI-powered verification | [AI Verification](./ai-verification.md) |
| Keep scan data when recreating the container | [Data Persistence](./data-persistence.md) |
| Update to a new release | [Updating & Lifecycle](./lifecycle.md) |

## Verify the service

Check container status and logs:

```bash
docker compose ps
docker compose logs -f taka
```

A healthy start-up log ends with a line indicating the Web UI is listening on `0.0.0.0:7331`.
