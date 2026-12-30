# context-cloud-lab

This [shared context](https://github.com/labonsky/context-cloud-lab) is for ChatGPT and other agents operating the existing LAB. Start with the user’s request and the current default branch. Read only the documents that apply.

**Use competitive bidding for every LAB assignment by default.** Claude Code and Gemini Neon High bid independently. ChatGPT (Astra) presents both bids, combines their strongest compatible parts into one proposal and chooses one agent to carry it out. Follow [LAB assignments](assignments.md) unless the user says otherwise. If you were called as a bidder, executor or reviewer, do only that step.

The [Work Commissioning Playbook](https://labonsky.com/playbooks/work-commissioning-playbook) includes a reusable assignment brief and a worked example.

| Task | Context |
|---|---|
| Any new assignment, including routine changes, documentation, lookups, research and live work | [LAB assignments](assignments.md) |
| Operational Validation, including workloads, benchmarks and trials on copies | [Written permission](assignments.md#operational-validation-needs-written-permission) |
| **Run LAB audit** · All repositories, documentation and live state with Claude Code and Gemini Neon High | [LAB audit](audit.md) |
| ChatGPT Work access, MCP or remote administration | [MCP access](mcp.md) |
| Debian setup, hardware, networking, installer pins or host checks | [LAB host](host.md) |
| OpenStack, Kolla, Terraform, Ironic, K3s or the cloud lab lifecycle | [OpenStack lab](openstack.md) |
| Basalt inference, benchmarks, model downloads or the model library | [Basalt](basalt.md) |
| New Wiki.js articles and updates | [Default writing style](wiki-sidebar.md#wiki-writing-style) |
| Wiki.js publishing, synchronization, navigation or recovery | [Wiki.js](wiki-sidebar.md) |
| Any Claude Code invocation, including usage checks, retries and delegated work | [Claude Code](claude-code.md) |
| Any Antigravity CLI (`agy`) task, including Gemini reviews, quota checks and retries | [Antigravity CLI](antigravity-cli.md) |

## Working rules

- **Before each validation run, agree on the scope with the LAB owner and get their explicit written permission.** General authorization is not enough. Follow the [Operational Validation rule](assignments.md#operational-validation-needs-written-permission).
- Keep research, advice and reviews read-only. For authorized changes, use GitHub for source and MCP for live work. The winning agent carries out the combined proposal. ChatGPT coordinates, inspects the output and verifies the result independently.
- For **Run LAB audit**, use [both reviewers](audit.md). Keep all review work within the scope of the [assignment](assignments.md).
- Check the target, live state and relevant repository instructions first. Preserve existing work. Keep one Debian LAB host, one configuration and one installation path.
- Explain changes and rollback briefly before acting. Pause for major architecture decisions, destructive changes or unresolved risks. If only the user can run a command, give one copyable block and wait for the result.
- For repository changes, work on a branch. Test and review the diff, open a PR and squash-merge when ready. Verify the default branch and any deployment. Delete the merged feature branch after checking it has no newer work.
- Update affected repositories and documentation. Record durable decisions, verified results and open work in the relevant context file. Use Git history for superseded details.
- Report what changed, what passed, what remains unverified and how to roll back. Avoid timeline estimates. Keep credentials, private host details, state files and raw logs out of Git.
