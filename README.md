# context-cloud-lab

This [shared context](https://github.com/labonsky/context-cloud-lab) is for ChatGPT and other agents operating the existing LAB. Start with the user’s request and the current default branch. Read only the documents that apply.

**ChatGPT (Astra), Codex CLI, Claude Code and Gemini Neon High follow the same four rules.**

1. **Stay within the request.** Each agent does only the work the owner asked for. A checklist cannot add work.
2. **Report real problems.** Each problem needs evidence that something is wrong in the agreed use. An unchecked item is a limit on the review. A possible future problem does not count as a finding.
3. **Offer changes only when asked.** A review ends with what the evidence shows. New features, extra checks and different ways of working belong in the answer only when the owner asks for them.
4. **Use everyday English.** Each answer starts with the result and explains why it matters. An agent who needs a technical term explains it in plain words.

For example, a wiki and repository audit checks whether the instructions match the code, the links work and the information is current. Checking a running machine, planning for a disk failure or designing a backup process requires a separate request.

Astra coordinates LAB work and verifies the result. Codex CLI runs separately on LAB and usually leads research, audits, implementation and follow-ups. Astra normally requests two independent read-only answers, one from Codex CLI and one from either Claude Code or Gemini Neon High. For a requested change, Astra combines the best parts of their proposals and chooses one agent to carry it out. A request to work directly skips bidding. The [assignment guide](assignments.md) applies to every role.

The [Work Commissioning Playbook](https://labonsky.com/playbooks/work-commissioning-playbook) includes a reusable assignment brief and a worked example.

| Task | Context |
|---|---|
| Any new assignment, including routine changes, documentation, lookups, research and live work | [LAB assignments](assignments.md) |
| Operational Validation, including workloads, benchmarks and trials on copies | [Written permission](assignments.md#operational-validation-needs-written-permission) |
| **Run LAB audit** · Read-only review of the requested material | [LAB audit](audit.md) |
| ChatGPT Work access, MCP or remote administration | [MCP access](mcp.md) |
| Debian setup, hardware, networking, installer pins or host checks | [LAB host](host.md) |
| OpenStack, Kolla, Terraform, Ironic, K3s or the cloud lab lifecycle | [OpenStack lab](openstack.md) |
| Basalt inference, benchmarks, model downloads or the model library | [Basalt](basalt.md) |
| New Wiki.js articles and updates | [Default writing style](wiki-sidebar.md#wiki-writing-style) |
| Wiki.js publishing, synchronization, navigation or recovery | [Wiki.js](wiki-sidebar.md) |
| Any Codex CLI task, including quota checks, retries and follow-ups | [Codex CLI](codex-cli.md) |
| Any Claude Code invocation, including usage checks, retries and delegated work | [Claude Code](claude-code.md) |
| Any Antigravity CLI (`agy`) task, including Gemini reviews, quota checks and retries | [Antigravity CLI](antigravity-cli.md) |

## Working rules

- The owner's request sets the limits for every step. Read only the relevant instructions and check the starting state of the requested work. Keep one Debian LAB host, one configuration and one installation path.
- Research, advice and reviews leave the original material and live systems unchanged. For a [LAB audit](audit.md#prepare-the-evidence), Astra may download repositories into private temporary copies on LAB. Reviewers have read-only access to the evidence. Fixes require separate authorization. Access to a live system does not add it to the review.
- **Every validation run requires prior agreement on its scope and the owner's explicit written permission.** This includes trials on copies. See [Operational Validation](assignments.md#operational-validation-needs-written-permission).
- For authorized changes, explain what will change and how it can be undone. Pause for a major design decision, a destructive action or an unresolved risk. If only the owner can run a command, provide one copyable block and wait for the output.
- Use GitHub for source changes and the LAB connection for requested live work. Preserve existing edits. Work on a branch, test and review the changes, open a pull request and squash-merge when ready. Verify the default branch and any authorized publication or deployment. Delete the merged branch after checking it has no newer work.
- Keep the affected documentation and handover current within the agreed task. Keep credentials, private host details, state files and raw logs out of Git.
- Report the result, relevant checks and any limits in plain English. For changes, include remaining risks and how to undo the work. Avoid time estimates.
