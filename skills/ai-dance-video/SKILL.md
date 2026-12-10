---
name: ai-dance-video
description: Create an AI dance video from a portrait using Danceo reference templates; requires the Danceo Video MCP server, an API key, and purchased credits.
version: 1.0.0
last_updated: 2026-12-10
compatible_agents:
  tested:
    - codex
    - claude
  untested:
    - copilot
    - cursor
    - vscode
categories:
  - design
  - marketing
job_roles:
  - designer
  - marketer
author: Danceo
github: jasonliu119
license: MIT
---

# AI Dance Video with Danceo

Use Danceo to animate a portrait using an available dance reference template. Register at [Danceo](https://danceo.ai/), obtain an API key and purchase credits; there are no free credits. See the [MCP guide](https://danceo.ai/mcp) for setup.

## Trigger phrases

- Make an AI dance video from this portrait.
- Animate this photo with a dance template.
- Check my Danceo video render.

## Workflow

1. Ask for a publicly reachable HTTPS portrait URL if none was supplied. Confirm permission to transform the image and likeness.
2. Call `get_credits` before rendering. Report the balance; do not assume trial credits.
3. Call `list_dance_templates`, choose a suitable template and use its returned ID exactly.
4. Confirm output duration is an integer from 5 to 30 seconds and no longer than the selected reference. For a cat template provide the number of portraits specified by `imageCount`; for a person or dog provide one portrait. The service may enforce a shorter maximum when long-video processing is unavailable.
5. Estimate 80 credits per requested output second under current API pricing. Ensure the balance covers it, then ask for confirmation unless the user has already clearly authorized a paid render. Call `create_dance_video` only after confirmation.
6. Retain the `job_id` and call `get_video_status` at a reasonable interval until success or failure. Return the video URL on success or the error and next step on failure.

Only Danceo showcase references returned by `list_dance_templates` are accepted; arbitrary reference video URLs are not supported. The service reports final cost in the creation response, charges the API key owner's balance, and applies its credit-restoration behavior to failed renders.

Use a sharp, well-lit portrait, match the framing and movement to the subject, and respect consent, privacy and copyright. Never impersonate someone deceptively or transform their likeness without permission.

## Troubleshooting

- Invalid key: [API key settings](https://danceo.ai/settings/apikeys).
- Insufficient credits: call `get_credits` and consult [pricing](https://danceo.ai/pricing).
- Unknown template: call `list_dance_templates` again and use a returned ID.
- Pending or processing job: continue polling without creating duplicate jobs unless requested.

## Links and attribution

- Homepage: https://danceo.ai/
- Product and MCP guide: https://danceo.ai/mcp
- Source: https://github.com/jasonliu119/danceo-ai-dance-mcp-skills

Copyright (c) 2026 Danceo. This skill is adapted from the source repository under the MIT License.

MIT License: Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
