# OpenAid Registry (Site B — partner)

Separate-origin partner site, called by GrantReady's eligibility agent.

Planned files (built Week 2):

- `index.html` — catalogue of 4–6 demo aid/grant programs (labelled demo data)
- `script.js` — program catalogue state
- `site-actions.js` — shared read actions: `list_programs`, `get_program_requirements`
- `registry.hocon` — single agent network (front_man: `program_registry_agent`)
- `agent-manifest.json` — manifest for peer callers
- `runtime/` — official browser runtime, copied unchanged from the spec repo
- Generated at build: `registry.network.json`, `agent-mcp.json`, `.well-known/`, `bridge/`
