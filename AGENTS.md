# agent-skills

Six portable Agent Skills for private-equity deal work (`skills/<name>/SKILL.md`), installed with `npx skills add horison-ai/agent-skills`. They drive the Horison MCP server, which agentic-chat-service serves.

## Area: Backend (agent-skills)

**Contracts with other repos**
- The skills call agentic-chat-service's MCP tools by name, often relying on defaults, and mirror its six MCP prompts as methodologies (`precedent-lookup` calls `get_firm_memory` with no `kind`). The tools and prompts are in `app/mcp_server/tools.py` and `prompts.py` there.
- A change in agentic-chat-service to a tool name, a default or a cap breaks a skill silently: nothing pins it. A test there that every tool and prompt named in `skills/` exists would close the naming gap only; the defaults and caps the skills rely on (such as the omitted `kind`) need their own checks.

**Testing and what an agent can verify**
- There is no code, CI or test suite, so there is no `.capy/setup.json`. Check a change by reading it against the current tool list in agentic-chat-service.
- Cannot verify: that a skill still works against the live MCP server.
