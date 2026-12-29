# context-cloud-lab

[Shared LAB context](https://github.com/labonsky/context-cloud-lab) for AI agents. Before starting, read each document that applies to the task. Skip the rest.

| Task | Context |
|---|---|
| Debian setup, hardware, networking, installer pins or host checks | [LAB host](host.md) |
| OpenStack, Kolla, Terraform, Ironic, K3s or the cloud lab lifecycle | [OpenStack lab](openstack.md) |
| Basalt inference, benchmarks, model downloads or the model library | [Basalt](basalt.md) |
| Wiki.js publishing, synchronization, navigation or recovery | [Wiki.js](wiki-sidebar.md) |
| ChatGPT Work access, MCP or remote administration | [MCP access](mcp.md) |
| Any Claude Code invocation, including usage checks, retries and delegated work | [Claude Code](claude-code.md) |

## Working rules

- Check live state before acting on dated results. Follow [AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md). For lab exercises, work only on the lab host and its guests.
- Keep one Debian machine, one configuration and one installation path.
- Use one Fish block per exercise when practical. Switch to Bash where specified.
- Explain changes and rollback first. Discuss architecture changes before implementation. Avoid timeline estimates.
- Review and squash-merge changes, verify the default branch and delete the merged feature branch.
- Record verified results in the owning project. Update the relevant context document with decisions, results and open work. Preserve guidance that still applies. Git retains earlier versions.
- Keep credentials, private host details, logs and state out of Git.
