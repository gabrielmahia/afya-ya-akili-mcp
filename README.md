# afya-ya-akili-mcp

> **Mental-health information only. Not therapy or medical advice.** This tool lists public services and rights information; it does not assess or treat anyone. If you or someone else is in danger, act now. In an emergency in Kenya, call **999** or **112**, or Kenya Red Cross **1199**. *Taarifa kwa jumla tu, si ushauri wa kitabibu.* Status: experimental, not clinically validated.

<!-- mcp-name: io.github.gabrielmahia/afya-ya-akili-mcp -->

[![afya-ya-akili-mcp Glama score](https://glama.ai/mcp/servers/gabrielmahia/afya-ya-akili-mcp/badges/score.svg)](https://glama.ai/mcp/servers/gabrielmahia/afya-ya-akili-mcp)

Install: `pip install afya-ya-akili-mcp` · Use with any MCP client.

> Kenya mental health via MCP — therapist finder, crisis lines, rights, workplace wellness

[![PyPI](https://img.shields.io/badge/PyPI-v0.1.0-blue)](https://github.com/gabrielmahia/afya-ya-akili-mcp)
[![License](https://img.shields.io/badge/License-MIT-green)](https://github.com/gabrielmahia/afya-ya-akili-mcp)
[![Layer](https://img.shields.io/badge/Layer-Social-purple)](https://github.com/gabrielmahia/afya-ya-akili-mcp)

## Install

```bash
pip install afya-ya-akili-mcp
```

## What it does

5 MCP tools covering Kenya mental health resources. 1st world equivalent: **BetterHelp / Mind UK**.

| Tool | Description |
|------|-------------|
| `mental_health_provider_finder` | Licensed mental health practitioners by county |
| `crisis_line_directory` | Kenya emergency and crisis lines compiled from public listings (2026-10-07): Befrienders Kenya +254 722 178 177 (Mon-Fri 9am-5pm), Kenya Red Cross 1199, 999/112; each entry says how many listings confirm it |
| `mental_health_rights` | Rights under Kenya Mental Health Act 2022 |
| `workplace_wellness_guide` | EAP programs, occupational stress, OSHA |
| `self_help_resources` | Online resources, support groups, self-care |

## Usage

```bash
# Run as standalone MCP server
afya-ya-akili-mcp

# Or add to Claude Desktop / any MCP client
# Add to your MCP config: {"command": "afya-ya-akili-mcp"}
```

## Part of the Kenya Coordination Infrastructure Stack

This is one of the MCP servers covering the coordination infrastructure of East Africa:

**Economic:** mpesa · mkopo · bima · soko · sifa · remit · kra · faida  
**Physical:** wapimaji · nishati · usafiri · ardhi  
**Social:** afya · afya-ya-akili · elimu · kazi · haki-ya-kazi · kilimo · jumuia  
**Civic:** nyumba · habari · mazingira · civic-agent-kit  

→ [The Nairobi Stack](https://gabrielmahia.github.io/nairobi-stack)  
→ [Full Portfolio](https://gabrielmahia.github.io)

## Trust Integrity

All data in this server is **clearly labeled DEMO** where synthetic. Verify all operational data with the relevant Kenyan government authority before use.

## License

MIT © Gabriel Mahia | [AI-KungFU](https://github.com/gabrielmahia) | contact@aikungfu.dev

> *Decision infrastructure for East Africa*

## Part of the East Africa Coordination Stack

This MCP server is part of the Kenya coordination infrastructure.
Connect it to [`africa-coord-bus`](https://github.com/gabrielmahia/africa-coord-bus) —
the coordination event bus that routes signals between domains automatically.

```bash
pip install africa-coord-bus
```

All servers: [pypi.org/user/gmahia](https://pypi.org/user/gmahia/)
Live demo: [coord-cascade-demo](https://github.com/gabrielmahia/coord-cascade-demo)

## IP & Collaboration

MIT licensed. Feedback via GitHub Issues only — pull requests are not accepted. Demo data is labeled DEMO and is not suitable for operational decisions. Full policy: [docs/architecture/IP_POLICY.md](docs/architecture/IP_POLICY.md). Security reports: see [SECURITY.md](SECURITY.md).

<!-- interconnect:v2 -->
## Part of the East Africa coordination stack

- **Install & run:** `pip install reli-cli && reli list` — the MCP servers on the [official MCP Registry](https://registry.modelcontextprotocol.io) under `io.github.gabrielmahia`
- **Evaluate any model on Swahili agent tasks:** [kipimo](https://github.com/gabrielmahia/kipimo) · [dataset](https://huggingface.co/datasets/gmahia/kipimo) · [leaderboard](https://huggingface.co/spaces/gmahia/kipimo-leaderboard)
- **Coordinate across servers:** [africa-coord-bus](https://pypi.org/project/africa-coord-bus/) — offline-first event bus with a built-in Kenya routing table
- **Datasets:** [huggingface.co/gmahia](https://huggingface.co/gmahia) · **Docs hub:** [nairobi-stack](https://github.com/gabrielmahia/nairobi-stack)

Model-agnostic by design: closed APIs, open-weight models, and small distilled models are all first-class citizens.
<!-- /interconnect:v2 -->
