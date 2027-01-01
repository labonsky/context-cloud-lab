# MCP access

[Shared LAB context](README.md) · [MCP repository](https://github.com/labonsky/mcp-cloud-lab) · [Setup and recovery](https://labonsky.com/applications/mcp-cloud-lab)

## ChatGPT Work access

- `mcp-cloud-lab` → `run_shell` starts Bash on the **Hetzner VPS**. Use it there for Wiki.js, the dispatch timer and MCP itself. No separate local agent is required.
- For the **Debian LAB host**, use Tailscale SSH from the VPS as the regular LAB user. Run host checks, libvirt, Basalt, [Codex CLI](codex-cli.md), [Claude Code](claude-code.md) and [Antigravity CLI](antigravity-cli.md) there. Resolve `~/projects` and `~/Codex` inside the remote shell.
- Each call starts fresh. The VPS working directory and `HOME` are temporary. Variables and directory changes do not persist. Confirm the machine and account before writes. Use `sudo -n` only for operations that need it.

## Reach the LAB host

Resolve the intended device from the private Tailscale inventory. Set `lab_user` and `lab_ip` in the same call using the established login and approved tailnet IPv4 address. The VPS administrator account holds the trusted SSH host key for that address. If verification fails, check the destination and key before continuing.

```bash
sudo -n ssh -o BatchMode=yes -o StrictHostKeyChecking=yes -o ConnectTimeout=8 "$lab_user@$lab_ip" 'bash -s' <<'LAB'
set -euo pipefail
hostname
id -un
LAB
```

The quoted delimiter keeps variable expansion on the LAB host. Keep host identifiers, keys and raw output private. For GitHub operations unavailable through the connector, check the account, origin and branch before using `gh` or Git on LAB. Install and authenticate `gh` separately when needed. Host bootstrap does not provide it. Match the repository’s object format when creating a temporary checkout.

## Long operations and recovery

- `run_shell` allows 30 seconds and 64 KiB of combined output. Commands can return 124 or 125 themselves. MCP adds `Timed out` for its own timeout (124) or `Output limit exceeded` for its output limit (125). On either limit, admin mode uses `sudo` and `pkill` to stop the local command session, including privileged children and separate process groups. Writes may be incomplete. A cleanup warning means local processes may remain after the fallback. Detached sessions and remote jobs can continue. Check the target before retrying.
- Start longer jobs on the target, detached from the MCP call. Use a private working directory, capture output and exit status, and poll from subsequent calls. Verify the actual result and remove only your temporary files. For services that must survive the job, see [cloud lifecycle](openstack.md#park-and-restart).
- If the connection drops during a restart, check the service and tunnel readiness from an independent administrator session. Refresh plugin tools after schema changes. Keep independent access available. The [revocation procedure](https://labonsky.com/applications/mcp-cloud-lab#revoke-access) covers both hosts.

## Installer recovery

- [Installer #10](https://github.com/labonsky/mcp-cloud-lab/pull/10) checks the input format before granting sudo. It starts the persistent service and enables it after readiness.
- [Installer #11](https://github.com/labonsky/mcp-cloud-lab/pull/11) preserves an existing grant and enablement after confirming the unit’s load, activity and enablement states. On failure it rolls back only its own changes and revokes a new grant. If shutdown is uncertain, it does not swap files. It keeps a private backup and reports incomplete recovery. After a successful rollback the prior service remains stopped. Check the service state and [recovery instructions](https://labonsky.com/applications/mcp-cloud-lab) before restarting from an independent console.
- Ordinary failure handling cannot run after power loss or SIGKILL. Check the grant, service, saved environment and root-only backup before retrying. Keep the backup private.
- On 29 December 2026, #11 passed 46 isolated scenarios. The deployed files matched, the service was active and enabled, and readiness returned 200. The installer was not rerun live.

## Verification · 29 December 2026

[MCP #9](https://github.com/labonsky/mcp-cloud-lab/pull/9) was deployed on the VPS. The restarted service was enabled, active and ready. Both live limits returned the expected codes and left no tested privileged child. Strict SSH and non-interactive sudo passed. Boot enablement was checked without rebooting. For rollback, restore the previous `server.py` and restart the service from independent administrator access.
