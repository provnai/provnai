<div align="center">

# ProvnAI

### Security and governance infrastructure for AI agents

[![Website](https://img.shields.io/badge/Website-provnai.com-6366f1?style=for-the-badge)](https://www.provnai.com)
[![Docs](https://img.shields.io/badge/Docs-www.provnai.com-22d3ee?style=for-the-badge)](https://www.provnai.com/docs/)
[![Discord](https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord)](https://discord.gg/vQuCnxSXx8)
[![X](https://img.shields.io/badge/X-@provnai-000000?style=for-the-badge&logo=x)](https://x.com/provnai)

</div>

ProvnAI builds runtime policy enforcement and governed-execution tooling for AI agents.

---

## ProvnAI projects

This page introduces the ProvnAI projects.

| Project | What it is | Status |
|------|------------|--------|
| [McpVanguard](https://github.com/provnai/McpVanguard) | Open-source MCP policy gateway (`v2.2.6`, MIT) | `LIVE (OSS)` |
| VEX Protocol | Governed-execution architecture and private implementation | `PRIVATE BUILD / EVALUATION` |
| [provnai.com](https://www.provnai.com) | Public website and content | `LIVE` |
| ProvnCloud | Existing platform and evidence-service assets | `REUSE UNDER EVALUATION` |

---

## McpVanguard — MCP policy gateway

**Apply configured policy to MCP tool calls routed through McpVanguard before they reach the upstream MCP server.**

```bash
pip install mcp-vanguard
vanguard start --config vanguard.yaml
```

- **Profiles (`monitor`, `balanced`, `strict`)** — `monitor` records would-block decisions while forwarding calls; it is for observation, not enforcement. Higher-enforcement profiles should be validated against the workflow before live use.
- **Rules and request checks** — Inspect configured tool names and selected request arguments. Configured matches can be blocked in enforcing profiles.
- **Optional Layer 2 semantic scorer** — Supports remote providers and local Ollama. A remote provider receives normalized tool-call data, including argument values; review provider terms and data handling before enabling it.
- **Integrity and drift checks** — Includes signed upstream manifests, capability baselines, and drift checks. This is not a full SBOM platform.

McpVanguard inspects routed MCP requests. It does not provide OS-level filesystem isolation, general network-egress control, universal injection detection, or a zero-false-positive guarantee. Coverage depends on routing, configuration, and profile.

**Status:** `LIVE (v2.2.6)` · [GitHub](https://github.com/provnai/McpVanguard) · [PyPI](https://pypi.org/project/mcp-vanguard/) · MIT License

---

## VEX Protocol — governed execution

VEX is ProvnAI's private governed-execution architecture and implementation, currently in active build and integration. Current work validates authority, replay, execution-boundary, evidence, and provenance behavior in supported paths.

The current implementation and tests do not establish a general production deployment, end-to-end writes to external business systems, authoritative post-write verification, or exactly-once external effects.

**Status:** `PRIVATE IMPLEMENTATION / EVALUATION BY ARRANGEMENT` · [VEX Protocol](https://www.provnai.com/vex-protocol)

---

## Start here

- **Evaluating routed MCP policy checks** → [McpVanguard on GitHub](https://github.com/provnai/McpVanguard)
- **Interested in a VEX evaluation** → [VEX Protocol](https://www.provnai.com/vex-protocol)
- **Looking for McpVanguard docs** → [McpVanguard documentation](https://www.provnai.com/docs/)

---

## Resources

- [McpVanguard Documentation](https://www.provnai.com/docs/)
- [Security Research](https://www.provnai.com/research)
- [Compliance and Governance](https://www.provnai.com/compliance)

---

## Licensing

Licensing and access terms vary by project:

- **McpVanguard** — MIT
- **VEX Protocol** — private implementation; evaluation access and terms by arrangement
- **Other components** — see the relevant project directory or repository
