# context-cloud-lab

This repository holds persistent LAB project context shared across AI agents.

- Start here, then read the [Basalt context](basalt.md) or [Wiki.js sync and navigation notes](wiki-sidebar.md) as needed. Check live state before acting on dated results.
- When the LAB changes, update the relevant sections with verified results, decisions and open work. Keep context that still applies across sessions. Git retains prior versions.

## All four projects complete · 27 December 2026

- [Project 1](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) is complete. The Debian serial login prompt confirmed the first instance boot.
- [Project 2](https://github.com/labonsky/cloud-lab/blob/main/docs/02-operations.md) is complete. Scheduling recovered, the replacement passed the guest check and Terraform reported no drift. Cleanup removed only the test instance. The Horizon instance remained ACTIVE.
- [Project 3](https://github.com/labonsky/cloud-lab/blob/main/docs/03-ironic.md) passed. Redfish and PXE provisioned Debian. SSH and cloud-init verified the guest. Release returned the node to `available` and preserved the original Horizon instance.
- [Project 4](https://github.com/labonsky/cloud-lab/blob/main/docs/04-kubernetes.md) passed. The K3s API returned `v1 → v2 → v1`. A new pod served v1 at the same Service address. Cleanup removed the test Service and Deployment.
- No core exercise remains. The archived exercises are optional and unverified. Inspect existing resources before repeating any setup.

## Park and restart

- Update `cloud-lab` and `lifecycle-cloud-lab` together. Startup reads the provider prefix from the host script and checks the Neutron gateway and bridge port before restoring the address.
- Use `bash ~/projects/lifecycle-cloud-lab/lifecycle.sh status` on the host before resuming. Use `park` or `start` as needed. Save work before stopping guests.
- The lifecycle command expects the completed single-instance lab. Leave the bare-metal target off and available. Keep the existing guest definitions, disks, SSH access and private configuration.
- After a transition, inspect PASS/WARN/FAIL. Repeat `bash ~/projects/lifecycle-cloud-lab/lifecycle.sh verify start` or use `verify park` for an offline check. [Verification and recovery](https://labonsky.com/infrastructure/virtualization#verify-the-lab-state) explains the exit codes and resource measurements.
- On timeout, inspect the current state before retrying. Do not rebuild to resume.

### Lifecycle complete · 27 December 2026

- Three unassisted cycles verified [persistence](https://github.com/labonsky/cloud-lab/pull/26), [readiness](https://github.com/labonsky/lifecycle-cloud-lab/pull/4) and [PR #6](https://github.com/labonsky/lifecycle-cloud-lab/pull/6). The lifecycle commands are ready for normal use.
- **Latest run** — `lifecycle-cloud-lab` at `78c366b` with `cloud-lab` at `2697873`. Park passed 7 checks and offline verification passed 6. The baseline, cold start and both follow-up checks each passed 20. No warnings, failures or startup stderr. All 59 unit tests passed.
- **Coverage** — The live container check passed immediately. Tests and simulations covered delayed readiness. A real proxy failure with this revision, power loss and guest login remain untested.

## Local inference

- [Local AI on Wiki.js](https://labonsky.com/local-ai) contains the [Basalt operating guide](https://labonsky.com/local-ai/basalt) and the [DeepSeek](https://labonsky.com/local-ai/deepseek) and [Mistral](https://labonsky.com/local-ai/mistral) benchmarks.
- [Model library](https://labonsky.com/local-ai/model-library) is live over tailnet HTTPS on port `28443`. It stays online while inference is stopped. Use the private DNS name from `sudo tailscale serve status`.
- [Check the inventory before each model download](basalt.md#model-download-checks) and verify dashboard discovery afterward.
- Check the [Basalt context](basalt.md) for verification status before continuing work.

## Lessons for a repeat run

- **Host** — Bootstrap and the checker now compare guest SSH key fingerprints. Restore a matching pair before creating a guest. Rebuilding erases its disk.
- **Kolla** — For a [Galaxy outage](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md#galaxy-outage), retry with `host/openstack.sh --bundled-collections`. Restore `ANSIBLE_COLLECTIONS_PATH` in new controller shells. Use `--use-test-images` only for prechecks. Verify both IPA checksums.
- **Redfish** — Reapply the temporary provider bridge address after a reboot. Restrict the emulator to the management interface and the trimmed target UUID. Verify exactly one system from the controller. Keep it running through release, then stop it.
- **Ironic** — Use the system-scoped profile for hardware management. Keep project scope for networking, images and servers. Cleaning can erase the target disk.
- **Nova** — The first bare-metal request had no Placement candidates. A later check found free custom capacity and the retry succeeded. The cause remains unconfirmed. Verify a matching allocation candidate before retrying.
- **UEFI** — [Fix #21](https://github.com/labonsky/cloud-lab/pull/21) covers both Debian cloud guests. Repeated reboot events explained the SSH failure. Rebuilding the disposable guest worked and erased its old disk.
- **K3s** — The first connection was refused. Use bounded retries and verify the response body and stable Service address after each rollout and pod replacement.
- Resume at the failed step. Check real state after a timeout. Avoid printing generated credentials.

## Documentation workflow · 29 December 2026

- Public English Markdown and attachments sync both ways. Edit Wiki.js or the private repository’s `main` branch. Preserve `articleId` and `dateCreated` on Git moves. Keep drafts, private content, operational state and secrets outside the public tree.
- The Hetzner VPS timer dispatches **Publish Wiki.js** on `main` at minute 30 UTC each hour. Relevant pushes and manual runs still sync both ways. GitHub cron is off. See [hourly verification](wiki-sidebar.md#hourly-verification) for run IDs, recovery and credential rotation. Keep the $0 Actions budget with overages blocked. Sync can pause if included compute runs out.
- Only Actions writes `wiki-live`. Keep Wiki.js on that branch in **Pull only** mode with its own scheduler at `0m`. Do not reset the branch, edit its verification file, use the retired laptop helper or run Force Sync to settle conflicts.
- [Sync checks and recovery](wiki-sidebar.md#two-way-synchronization) cover the acceptance tests and rollback. For conflicts preserve both versions, [reconcile the changed path](https://labonsky.com/applications/wikijs/github-integration#resolve-a-conflict), then run the workflow and check the guest page, files and sidebar.

## Wiki.js and MCP · 28 December 2026

- [Wiki.js 3.13.0](wiki-sidebar.md#maintenance-and-recovery) is live. The pre-upgrade database restore passed. Git uses SHA-256 on fresh checkouts. Actions validates the full guest page set and article sources before replacing navigation. Keep Home published and restricted content out of the public tree.
- [Section discovery](wiki-sidebar.md#section-discovery) updates Home and the sidebar together. Keep the overview and child IDs when moving a section. Move a section with its directory. Deleting only the overview keeps the children.
- [Recursive sidebar menus](wiki-sidebar.md#recursive-sidebar-menus) expand in place. Actions rebuilds the guest links after sync and cleanup. The Wiki.js theme groups them by path. The separate folder panel stays off.
- [Article indexes](wiki-sidebar.md#article-indexes) update automatically on Home and every [nested overview](wiki-sidebar.md#nested-sections). Preserve the marked regions when editing surrounding content.
- [Article moves](wiki-sidebar.md#article-moves) use permanent IDs on all 47 public pages. Keep `articleId` across rewrites and moves. Back-to-back moves, redirects, link updates and deletion passed live checks.
- The [MCP guide](https://labonsky.com/applications/mcp-cloud-lab) appears under Applications. Guest checks covered the guide and all six updated pages. The [MCP README](https://github.com/labonsky/mcp-cloud-lab/pull/8) links to the guide.
- Live checks matched the installed server and systemd unit to Git, confirmed readiness and boot enablement and verified local and remote non-interactive sudo. No access changes or reboot were needed. The tailnet example documents the required path. It is not an export of the full policy.

## ChatGPT Work access

- The local Codex investigation is complete. ChatGPT Work uses the private MCP tunnel and direct Bash for approved administration tasks. No separate local agent is required.
- A live service restart passed on 28 December 2026. Fresh calls verified readiness, local sudo and remote sudo over Tailscale SSH. Boot enablement was checked without rebooting the host. A request can time out during a restart. Check state before retrying changes.
- The [MCP guide](https://labonsky.com/applications/mcp-cloud-lab) documents the persistent systemd service, permission scope, recovery and rollback. Check the service and tunnel readiness from a separate administrator session if the tool becomes unreachable.
- Use the connected tool for authorized checks. Confirm the target and use non-interactive sudo only when needed. The earlier tests required no approval prompts. Future prompts depend on the action and current plugin permissions.
- Keep keys, host identifiers and command output out of Git. Refresh the plugin tools after changing the MCP schema.

### Ask Claude directly

- **Pass `--effort` explicitly on every Claude Code invocation**, including `/usage`, retries, resumed sessions and background jobs. Use `--effort medium` for routine work and `--effort high` for harder tasks such as upgrades or diagnosis when quota allows. Never rely on saved defaults or change the user’s interactive settings.
- Verified on 29 December 2026. ChatGPT Work used `mcp-cloud-lab` → `run_shell` on the VPS → Tailscale SSH → Claude Code on the LAB host for independent DeepSeek research. The regular LAB user already has Claude Code signed in.
- For an independent opinion, send the question and relevant public context without your recommendation. Compare the answers afterwards.
- **Before and after every Claude task**, including research and implementation, check the subscription as the regular LAB user. Run this separately from the task so `/usage` stays enabled.

```bash
printf '%s\n' '/usage' | ~/.local/bin/claude -p --effort medium --tools "" --strict-mcp-config \
  --permission-mode dontAsk --no-session-persistence --output-format stream-json --verbose |
  jq -c 'select(.usage_report) | .usage_report.rate_limits.limits[]? | {kind,scope,percent,resets_at,severity}'
```

- Read the session, weekly and any model-specific percentages **used** and reset times. If the rows are missing, check plain `/usage` or report unknown. Keep live figures out of Git.
- Fit the task to the tightest applicable limit. Send only essential context, request a concise answer and avoid repeated calls. If capacity is low, narrow the task or finish locally. If exhausted, report the reset time and skip retries. Never enable paid usage without approval.
- Include the starting figures and the usage instruction below in **every task prompt**. Use `--output-format json` for both research and implementation. For `--output-format stream-json --verbose`, read the final `result` event. For web research, replace the first two strings and run outside a checkout.

```bash
printf '%s\n' 'Your research question' 'Starting plan usage: <used percentages and resets>' \
  'Conserve the available allowance. If a limit is close, stop at a safe point and list unfinished work. End with a brief usage report covering tokens used, plan usage, resets and warnings. Label starting figures and mark anything you cannot measure as unknown. Do not guess.' |
  ~/.local/bin/claude -p --effort medium --output-format json \
    --tools WebSearch,WebFetch --allowedTools WebSearch,WebFetch \
    --strict-mcp-config --disable-slash-commands --permission-mode dontAsk |
  jq '{is_error, result, modelUsage}'
```

- **Report usage to the user** alongside the outcome. Include before/after percentages, resets, warnings and per-model input, cache writes, cache reads and output tokens. Take counts from the final [`modelUsage`](https://code.claude.com/docs/en/agent-sdk/cost-tracking) in the task JSON, including subagents. For resumed sessions subtract the previous totals. If the task ends without a final result, flag missing counts. Never infer remaining tokens from plan percentages or API prices.
- **Tested 29 December 2026** with Claude Code 2.1.358. Both `/usage` checks used zero model tokens. Claude could report the supplied starting figures. The CLI returned the final token counts after Claude answered.
- `run_shell` has a 30-second limit. For longer research, start a detached job on LAB and collect its output in a later call.

### Delegate implementation to Claude

- For work the user has authorized, pass the chosen effort level through MCP. For example, the [Basalt v0.12.0 upgrade](basalt.md) used `claude -p --effort high`. Record the starting state, define the scope and enable only the tools needed for the task.
- Require Claude to finish with a report covering files and systems changed, tests and results, skipped or failed steps, remaining risks, rollback instructions and usage.
- After Claude finishes, independently audit its report against the original request. Review the full diff, check the live system against the starting state and rerun relevant checks. Look for unreported changes and missing work.
- Complete the audit before merging or declaring success. Tell the user what you verified and flag any unresolved discrepancies.

## Repositories

- [mcp-cloud-lab](https://github.com/labonsky/mcp-cloud-lab) — private tunnel installation and administration.
- [basalt-cloud-lab](https://github.com/labonsky/basalt-cloud-lab) — standalone DeepSeek and Mistral inference on both GPUs, separate from bootstrap.
- [check-cloud-lab](https://github.com/labonsky/check-cloud-lab) — read-only host audit. Run `sudo -v` then `./check-cloud-lab.py` as the regular user.
- [models-cloud-lab](https://github.com/labonsky/models-cloud-lab) — read-only dashboard, installed by bootstrap and verified by the host checker.
- [bootstrap-cloud-lab](https://github.com/labonsky/bootstrap-cloud-lab) — host setup, Fish, tools and boot settings.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensors, DKMS and kernel headers.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — NVIDIA driver, CUDA Toolkit and boot-time GPU limits.
- [network-fixes-cloud-lab](https://github.com/labonsky/network-fixes-cloud-lab) — MAC naming, 10 GbE support, active-backup bonding and recovery.
- [bios-cloud-lab](https://github.com/labonsky/bios-cloud-lab) — firmware settings for virtualization.
- [virtualization-cloud-lab](https://github.com/labonsky/virtualization-cloud-lab) — KVM, libvirt and guest SSH key setup.
- [lifecycle-cloud-lab](https://github.com/labonsky/lifecycle-cloud-lab) — park, start and inspect the completed lab.
- [cloud-lab](https://github.com/labonsky/cloud-lab) — OpenStack, operations, bare metal, then Kubernetes.
- [context-cloud-lab](https://github.com/labonsky/context-cloud-lab) — shared project context for AI agents.

## Working rules

- Follow [AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md). For lab exercises, work only on the lab host and its guests.
- Keep one Debian machine, one configuration and one installation path.
- Pin each `<repository>-setup.sh` by commit and SHA-256 in `bootstrap.sh`. After squash merges, refresh dependent pins, the bootstrap README checksum and the checker’s baseline and staged file hashes.
- Use one Fish block per exercise when practical. Switch to Bash where specified.
- Explain changes and rollback first. Discuss architecture changes before implementation.
- Create guests only as needed. Defer advanced GitOps, offline deployment and monitoring.
- Review and squash-merge changes. Verify the default branch. Avoid timeline estimates.
- Record verified lab results in the owning project. Keep credentials, private host details, logs and state out of Git.
