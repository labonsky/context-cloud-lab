# MCP access

[Shared LAB context](README.md) · [MCP installation and administration](https://github.com/labonsky/mcp-cloud-lab)

## ChatGPT Work access

- ChatGPT Work uses the private MCP tunnel and direct Bash for approved administration tasks. No separate local agent is required.
- Confirm the target. Use non-interactive sudo only when needed. Approval prompts depend on the action and current plugin permissions.
- The [MCP guide](https://labonsky.com/applications/mcp-cloud-lab) covers the persistent systemd service, permissions, recovery and rollback. Its tailnet example shows only the required path. If the tool becomes unreachable, check the service and tunnel from a separate administrator session.
- A request can time out during a restart. Check state before retrying changes.
- Keep keys, host identifiers and command output out of Git. Refresh the plugin tools after changing the MCP schema.
- Before calling Claude through MCP, read [Claude Code](claude-code.md) for effort, usage and audit requirements.

## Verification · 28 December 2026

- The installed server and systemd unit matched Git. A live restart passed. Fresh calls verified readiness, local sudo and remote sudo over Tailscale SSH with no approval prompts. Boot enablement was checked without rebooting the host or changing access.
- The [MCP README](https://github.com/labonsky/mcp-cloud-lab/pull/8) links to the Wiki.js guide under Applications. Guest checks covered the guide and all six updated pages.
