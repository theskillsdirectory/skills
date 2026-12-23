---
name: wechat-official-account-ops
description: Host and auto-operate a WeChat Official Account (公众号) end to end in Muse — QR-login takeover, hotspot topic selection, original writing, licensed real-photo illustration, newspaper-style layout, and scheduled publishing with admin QR confirmation before publish. Trigger phrase 帮我托管微信公众号.
version: 1.2.0
last_updated: 2026-12-23
compatible_agents:
  tested: []
  untested:
    - claude
    - copilot
    - cursor
    - vscode
    - codex
categories:
  - marketing
  - writing
  - productivity
job_roles:
  - marketer
  - writer
author: oaze-aigc
github: oaze-aigc
license: mit
---

## What this skill does

Hosts and auto-operates a WeChat Official Account (微信公众号, subscription or
service account) end to end: QR-login takeover of mp.weixin.qq.com, read-only
account audit, positioning/column setup, daily hotspot topic selection,
original writing (800–1500 characters per article), licensed real-photo
illustration with per-image license checks and attribution, newspaper-style
layout, draft saving, and morning/evening scheduled publishing runs.

Upstream repository (full skill, templates and docs):
https://github.com/oaze-aigc/wechat-official-account-ops-skill (MIT, v1.2.0)

## When to use it

- A solo creator wants a personal subscription account run on a stable daily
  cadence without manually logging into the WeChat backend every day.
- A local-media account wants local hotspots prioritised in the daily mix.
- A company/institution service account wants articles prepared as drafts on a
  monthly mass-send schedule, with a human final review before sending.

## Trigger phrases

- "帮我托管微信公众号" (the trigger phrase)
- "托管/自动运营我的公众号"
- "对标一个媒体账号，帮我定栏目和日更节奏"

## Example

User (in Muse): "帮我托管微信公众号，栏目叫 XX 看热点，每天早晚各三篇"

The agent then: asks the admin to scan a QR code to log in, audits the account
read-only, confirms positioning, prepares three articles per run (headline /
livelihood / life-relevant), uses only licensed real photos, saves drafts or
schedules the send, and reports titles and status after publishing.

## Notes

- **Runtime requirement, stated plainly:** this skill was built and tested in
  the Muse agent environment, where account login-state takeover and
  scheduled sending are handled by Muse. It has **not** been tested on
  Claude, Copilot, Cursor, VS Code or Codex, which is why `tested` is empty
  above — the workflow itself is plain SKILL.md instructions, but the
  browser-login and scheduling parts depend on the host agent. Without a
  Muse environment it works as a workflow reference only.
- **Admin QR confirmation cannot be bypassed:** first takeover needs the
  account admin to scan a QR code, and publishing requires admin QR
  confirmation (a WeChat safety mechanism). Login sessions drop and must be
  re-scanned; the skill never bypasses verification. It does not promise
  unattended, zero-human operation.
- **No follower-growth promise:** the skill fixes the daily production
  pipeline; reads and follower growth depend on topics and the account itself.
- Original writing only: benchmark outlets are used for topic/title/structure
  reference, never copied without written authorization; AI-assistance
  disclosure is kept; images are licensed real photos only, never AI images
  passed off as real photography.
