# 🎓 trainingOracle

> **Status (2026-12-10): on hold.** The tools of this server currently answer `tool_unavailable` (only the health check responds); they are not available for use and are not sold. The endpoint below is kept for reference. Current tool classes (FREE / PAID / HOLD): https://tooloracle.io/.well-known/x402.json (`routes[].commercial_class`)

**DORA Execution MCP Server** | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-8-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-On_hold-9E9E9E?style=flat-square)
![Bus](https://img.shields.io/badge/Oracle_Bus-Connected-00C853?style=flat-square)

## Quick Connect (on hold: tools answer `tool_unavailable`)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/training/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "trainingoracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/training/mcp/"]
    }
  }
}
```

## Tools (8)

| Tool | Description |
|------|-------------|
| `register_training` | Register a training program. |
| `log_completion` | Log training completion. |
| `board_training` | Management body ICT risk training compliance (Art. 5(4)). |
| `role_requirements` | Define/view training requirements per role. Set add=true. |
| `compliance_check` | Training compliance by department/type. |
| `gap_report` | Identify untrained staff gaps. |
| `evidence_bundle` | Training evidence for audit. |
| `health_check` | Server status. |

## Pricing

Not available while on hold (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

trainingOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.

### DORA Coverage

**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (on hold): `https://tooloracle.io/training/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
