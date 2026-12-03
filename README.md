# WireGraft Kiro Power

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

> **Status: in development for Kiroween 2026.** Kiro Power that packages the WireGraft incident workflow (specification: `SSOT-Kiroween.md` §10.7 in the main `wiregraft` repository; requirement REQ-K-09, priority SHOULD).

## Planned layout [VERIFY-BUILD]

The file names follow the current Kiro Powers format and are confirmed against the Kiro documentation before release:

| File | Purpose |
| --- | --- |
| `plugin.json` | Power name, description, keywords |
| `mcp.json` | Connects the `wiregraft` MCP server (tools: `ir_suggest`, `ir_validate`, `graft_verify`, `graft_activate_observe`, `graft_status`) |
| `skills/graft-incident/SKILL.md` | Incident workflow for the agent: read typed features, propose an IR, report the computed tier, request a dry run; never enforce, approve, sign or revoke |

The legacy `POWER.md` format is not used.

## Requirements

Release binaries of the main `wiregraft` repository (the MCP server).

## License

Apache-2.0, see [`LICENSE`](LICENSE).
