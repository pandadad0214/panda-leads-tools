# Panda Leads Tools

[![pandadad0214/panda-leads-tools MCP server](https://glama.ai/mcp/servers/pandadad0214/panda-leads-tools/badges/score.svg)](https://glama.ai/mcp/servers/pandadad0214/panda-leads-tools)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-pandadad0214-panda-leads-tools-c83c30e7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-pandadad0214-panda-leads-tools-c83c30e7)

<!-- mcp-name: io.github.pandadad0214/panda-leads-tools -->

Give Claude, Cursor or any MCP client 16 public lead-generation and dataset cleanup tools: local businesses, healthcare providers, podcasts, hiring signals, company enrichment and team pages, new Florida, Texas, New York and Colorado businesses, French companies, permits, carriers, nonprofits and H-1B sponsors. Each tool runs one public-data Apify Actor on your own Apify account and is priced per result. Part of the [Panda Federation](https://github.com/pandadad0214/panda-federation-tools) toolkit (48 tools in four focused servers).

> **What it is not:** not a scraped personal-email broker or monthly SaaS — this is a free, MIT-licensed local Python MCP server (`uvx panda-leads-tools`) over official public registries and company websites. **Pricing:** free to install; Apify Actor runs bill per event to your own Apify account ([live list rates](https://pandafederation.com/pricing.html)). **Product page:** [pandafederation.com/mcp/panda-leads-tools/](https://pandafederation.com/mcp/panda-leads-tools/) · **Try free (no key):** [Free browser H-1B Sponsor Explorer](https://pandafederation.com/tools/h1b-visa-sponsors/) · **Free keyless Remote MCP:** `https://mcp.pandafederation.com/mcp`.

[![PyPI](https://img.shields.io/pypi/v/panda-leads-tools)](https://pypi.org/project/panda-leads-tools/)
[![Latest Release](https://img.shields.io/github/v/release/pandadad0214/panda-leads-tools?label=latest%20release)](https://github.com/pandadad0214/panda-leads-tools/releases/latest)
[![Umbrella](https://img.shields.io/badge/index-panda--federation--tools-blue)](https://github.com/pandadad0214/panda-federation-tools)
[![Apify Store](https://img.shields.io/badge/Apify_Store-pandadad0214-00a3ff)](https://apify.com/pandadad0214)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

<a href="https://launchmcp.co?utm_source=badge&utm_medium=referral" target="_blank" rel="nofollow noopener noreferrer"><img src="https://launchmcp.co/featured-badge.png?v=1" alt="Featured on Launch MCP" width="200" height="52" /></a>
[![Approved on SaaSHub](https://cdn-b.saashub.com/img/badges/approved-color.png?v=1)](https://www.saashub.com/panda-federation-tools?utm_source=badge&utm_campaign=badge&utm_content=panda-federation-tools&badge_variant=color&badge_kind=approved)
[![Listed on Submit AI Tools](https://submitaitools.org/static_submitaitools/images/submitaitools.png)](https://submitaitools.org/pandadad0214-github-io-panda-federation-tools/)

## Part of [Panda Federation](https://pandafederation.com/)

[![Part of Panda Federation](https://pandafederation.com/assets/badge.svg)](https://pandafederation.com/)

This project is a module of the Panda Federation — public-data tools, MCP servers, and local-first apps in one catalog. See the rest of the work, including books when they publish and the matching free or paid editions of this tool, at the [official site](https://pandafederation.com/).

Follow on X: [@PandaFedHQ](https://x.com/PandaFedHQ)

## How to use this

```bash
uvx panda-leads-tools
```

1. **Get a free Apify token** at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) (the free plan includes $5 of monthly credit) and install [uv](https://docs.astral.sh/uv/).
2. **Add the server to your MCP client:** command `uvx`, args `["panda-leads-tools"]`, env `APIFY_TOKEN` (Cursor JSON below).
3. **Ask in plain words**, e.g. "List dentists in Phoenix, AZ with a website and phone number, then enrich their domains." Start with one or two inputs and read the `summary` / `agentSummary` line before widening.

```json
{"mcpServers": {"panda-leads-tools": {"command": "uvx", "args": ["panda-leads-tools"], "env": {"APIFY_TOKEN": "apify_api_YOUR_TOKEN"}}}}
```

## For AI agents

| Field | Value |
| --- | --- |
| Purpose | Focused MCP server with 16 public lead-generation tools: local businesses, healthcare providers, podcasts, hiring signals, company enrichment and team pages, new Florida, Texas, New York and Colorado businesses, French companies, permits, carriers, nonprofits and H-1B sponsors. |
| Use when | A task needs a prospect or account list built from official or open public data (registries, open maps, public job boards, company websites). |
| Do not use when | You need LinkedIn, logged-in or paywalled data, scholarly sources (use `panda-research-tools`), federal funding (`panda-public-funding-tools`) or security audits (`panda-web-security-tools`). |
| Install | `uvx panda-leads-tools` (stdio, Python 3.11+) |
| Auth | `APIFY_TOKEN` env var; runs bill to that Apify account. |
| Tools | 16, listed under [Tools](#tools-16) |
| Outputs | JSON rows plus a one-line `summary` / `agentSummary`; Excel/CSV files on the Apify run. |
| Side effects and cost | Starts Apify runs; pay per result; empty runs are not charged per result; `run_max_charge_usd` caps each call. Read-only toward third-party sites. |

## Start-of-year checklist workflow

To build a first-quarter prospect list, collect a small sample from `building_permit_leads`, `colorado_new_business_leads`, or `nonprofit_leads_irs`, deduplicate it with `dataset_merge_dedupe`, then enrich only the selected companies with `company_website_enricher`. Review inferred emails and missing fields before contacting anyone.

Start with one to three items and set `run_max_charge_usd` on each call.

## Other ways to install

From the umbrella package (same tools):

```bash
uvx --from panda-federation-tools panda-leads-tools
```

From this repo instead of PyPI:

```bash
uvx --from git+https://github.com/pandadad0214/panda-leads-tools panda-leads-tools
```

Docker (stdio):

```bash
docker build -t panda-leads-tools .
docker run -i --rm -e APIFY_TOKEN panda-leads-tools
```

Cursor / Claude / VS Code: command `uvx`, args `["panda-leads-tools"]`, env `APIFY_TOKEN`.

Official MCP Registry name for this stdio package: `io.github.pandadad0214/panda-leads-tools` ([server.json](server.json)). Registry clients install the PyPI package with `uvx panda-leads-tools`. The git command above stays the install path from this repo.

## Use with Gemini CLI

Install this repo as a [Gemini CLI extension](https://geminicli.com/docs/extensions/) (adds the MCP server plus a short `GEMINI.md` context file). Needs [Gemini CLI](https://geminicli.com/), [uv](https://docs.astral.sh/uv/), and a free [Apify token](https://console.apify.com/settings/integrations).

```bash
gemini extensions install https://github.com/pandadad0214/panda-leads-tools
```

The extension prompts for `APIFY_TOKEN` on install and launches the server with `uvx panda-leads-tools`. Gallery listing is automatic once this public repo carries the `gemini-cli-extension` topic and a root `gemini-extension.json` (crawled daily).

## Tools (16)

- `npi_provider_lists`: NPI Registry providers by specialty, state, city, ZIP or a batch of NPI numbers
- `podcast_leads_finder`
- `local_business_leads`
- `company_hiring_signals`
- `company_website_enricher`
- `company_team_finder`
- `trucking_company_leads`
- `nonprofit_leads_irs`
- `building_permit_leads`
- `florida_new_business_leads`
- `texas_new_business_leads`
- `new_york_new_business_leads`
- `h1b_lca_sponsor_leads`
- `colorado_new_business_leads`
- `france_company_leads`
- `dataset_merge_dedupe`: merge, deduplicate and normalize Apify Datasets, JSON, JSONL or CSV URLs or inline arrays

Each tool runs one Apify Actor on your account. Empty runs are not charged per result; every call is capped by `run_max_charge_usd`. Full schemas and prices: [umbrella README](https://github.com/pandadad0214/panda-federation-tools#domain-tool-lists).

## Rate limits, errors, and output shape

- **No double-charge retries:** Inherits `panda-federation-tools` retry behavior—only pre-run failures where no Actor run started (HTTP `429` rate limits and connection errors, up to 2 attempts) are retried, honoring `Retry-After` headers capped at 30s.
- **Fresh runs & free keyless option:** Every tool runs fresh on your `APIFY_TOKEN` (empty runs are not charged per result). For free, keyless, edge-cached lookups (9 tools including USGS Earthquakes), use `https://mcp.pandafederation.com/mcp` (policy & worked examples at `https://mcp.pandafederation.com/metadata.json`).
- **Worked JSON output shape (success):**

```json
{
  "actor": "pandadad0214/h1b-lca-sponsor-leads",
  "count": 1,
  "agentSummary": "h1b_lca_sponsor_leads: returned 1 item(s) from pandadad0214/h1b-lca-sponsor-leads.",
  "items": [
    {
      "employer": "Example Robotics Inc.",
      "state": "AZ",
      "certifiedFilings": 14,
      "medianWage": 138000
    }
  ]
}
```

- **Structured error payload (`isError: true`):**

```json
{
  "error": "Apify rate limit reached. Retry after 12s.",
  "code": "rate_limited",
  "status": 429,
  "retryable": true,
  "retry_after_seconds": 12.0,
  "actor": "pandadad0214/h1b-lca-sponsor-leads"
}
```

## Sibling domain servers

- [`panda-research-tools`](https://github.com/pandadad0214/panda-research-tools) — Scholarly integrity and papers: citation checks, literature and PubMed search, academic experts, PDF tables, Wayback Machine snapshots, topic trends.
- [`panda-public-funding-tools`](https://github.com/pandadad0214/panda-public-funding-tools) — Public money, filings and safety monitors: grants, contracts, SAM.gov bids, SBIR/STTR topics, SEC financials, clinical trials, Federal Register, recalls, VIN decode, EU tenders.
- [`panda-web-security-tools`](https://github.com/pandadad0214/panda-web-security-tools) — Site, email and agent safety: SPF/DKIM/DMARC audits, AI/SEO readiness, website change monitoring, hidden AI instructions scanner, bulk domain WHOIS/expiry, broken link checker, RSS and Atom feed monitor.

Index / compatibility mega-server: [panda-federation-tools](https://github.com/pandadad0214/panda-federation-tools) (use only when you truly need every tool).

## TDQS standard

New tools join this domain only while the count stays in the 3–15 band. Descriptions follow the checklist in the umbrella repo. See [tdqs-standard](https://github.com/pandadad0214/panda-federation-tools) / project docs.

Built by Panda Federation. MIT licensed.