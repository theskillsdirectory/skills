---
# ⚠️ IMPORTANT: Keep description on ONE line only — multi-line breaks the skill silently with no error
name: leadsets-account-research-brief
description: Turns a company domain into a one-page account brief with what the company sells, who it sells to, firmographics and grounded opening angles, using the Leadsets MCP server
version: 1.0.0
last_updated: 2026-12-17
compatible_agents:
  tested:
    - claude
  untested:
    - copilot
    - cursor
    - vscode
    - codex
categories:
  - research
  - marketing
job_roles:
  - marketer
  - researcher
author: Leadsets
github: leadsets
license: MIT
---

## What this skill does

Turns a company domain into a one-page brief covering what the company sells, who it sells to, the customers it names on its site, its firmographics, and two or three opening angles worth using. It reads the company's public website with the Leadsets `scrape_company` tool and adds firmographics with `enrich_company`, so every claim traces back to a scraped or enriched field.

Source: [leadsets/leadsets-skills](https://github.com/leadsets/leadsets-skills/tree/main/skills/account-research-brief) (MIT), by Leadsets.

## Requirements

- The Leadsets MCP server connected to your agent at `https://mcp.leadsets.ai` ([setup](https://www.leadsets.ai/docs/mcp)). Clients that support OAuth sign in to Leadsets; others send the Leadsets API key as an `Authorization: Bearer` header.
- A Leadsets account. [Sign up free](https://www.leadsets.ai/signup): 1,000 free enrichments plus 100 free search records, no card. `scrape_company` uses scrape units, which are an add-on on paid plans.

## When to use it

- Before a sales call, to prep account notes from a domain.
- To research a list of target accounts and find an opening angle for each.
- To understand what a company sells and who it sells to, from its own pages.

## Trigger phrases

- "Research northwind.co before my call tomorrow"
- "Read stackfold.io and tell me who they sell to and what they'd care about"
- "Give me a one-page brief and opening angles for each of these target accounts"
- "Prep account notes for a deal review from a list of domains"

## Steps

1. **Confirm domains and offer.** Normalise the domains (lowercase, strip protocol and paths, remove duplicates). Ask what the user sells if it is unclear; otherwise continue.
2. **Check limits.** Call `get_usage` (free) and read the scrape units and enrichment records left.
3. **Probe one domain.** Call `scrape_company` on the first domain, check that the products, audience and key links came back, and estimate the units for the whole run.
4. **Scrape the rest.** Call `scrape_company` for each remaining domain. Mark unreadable sites and move on. On 429, wait for `Retry-After` and retry once.
5. **Add firmographics.** Call `enrich_company` for each domain to get industry, headcount band, location and stack. On 404, note "no firmographics".
6. **Write the brief.** For each domain: one-line summary, what they sell, who they sell to, customers named on the site, firmographics, and two or three angles that tie a specific fact to the user's offer. Label anything inferred as inference.
7. **Deliver.** Return one brief per domain in chat, or write them to a Sheet or CSV, and finish with a short run summary.

## Example

> Research northwind.co, stackfold.io and parcelry.co. We sell a pipeline forecasting tool to RevOps teams. Give me a brief and opening angles for each.

The agent returns three briefs, each with a summary, audience, firmographics and two or three sourced angles.

## Notes

- Only public company pages are read; nothing behind a login or paywall.
- The brief does not find contacts or emails. Use a contact search or enrichment step for people.
- Do not invent customers, pricing, revenue or pain points that the scraped and enriched fields do not support.
- More Leadsets skills: https://github.com/leadsets/leadsets-skills
