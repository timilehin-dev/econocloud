# EconoCloud: agent quick start

EconoCloud is an agent-first statistical and econometric analysis platform. Any agent
(Claude, ChatGPT, Gemini, Codex, Cursor, OpenClaw, Hermes, or a local agent) can run
the full workflow with tool calls only.

- Engine base URL: https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run
- Authentication: none (public launch). No API key is required.
- Transports: REST under /v1 and MCP (Streamable HTTP) at POST https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/mcp
- Tools: 30 first-class tools, identical over both transports

Canonical, always-current instructions:
1. GET https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/agents.md and follow it (integration and protocol guide).
2. GET https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/llms-full.txt for the complete 30-tool specification.
3. GET https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/openapi.json for the REST schema (GPT actions / Gemini extensions).
4. MCP clients: GET https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/mcp.json for a ready-made client config.

Rule 0: never compute statistics or transform data locally. Ingest, confirm, then
call tools: wf_ingest, wf_transform, describe_series, test_unit_root,
estimate_ardl, run_diagnostics, chart_series, render_table_png, export_spool.

This static site mirrors documentation for human readers at /docs.html; the gateway
endpoints above are the machine sources of truth (v0.4.2).
