# handover-cloud-lab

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

- **Verified 27 December 2026** — [Basalt v0.11.0 results](https://github.com/labonsky/basalt-cloud-lab#verified-results) at launcher `ff19b1c`. Installation, SHA-256 verification, DeepSeek loading, Tailscale chat and stop/start passed.
- Keep split mode, direct NVMe reads, one request and automatic workers (15). Split beat peer and single GPU at 3,600 MT/s. Raising memory speed to 6,000 MT/s improved generation by 30–37% with 15 workers. Conversation reached 67.5 tokens/s and code 76.2 tokens/s.
- A 197K-token prompt passed recall. The full 1M context remains untested. In a separate prompt test, 1,500 new tokens averaged 3.19 s to first token. PCIe transfers account for a roughly 2 s lower bound. The remaining delay is unresolved.
- Park the cloud lab before inference. From the Basalt checkout, run `python3 basalt.py start`. Keep the console key private. Run `python3 basalt.py stop` before restarting the guests.

## Lessons for a repeat run

- **Host** — Bootstrap and the checker now compare guest SSH key fingerprints. Restore a matching pair before creating a guest. Rebuilding erases its disk.
- **Kolla** — For a [Galaxy outage](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md#galaxy-outage), retry with `host/openstack.sh --bundled-collections`. Restore `ANSIBLE_COLLECTIONS_PATH` in new controller shells. Use `--use-test-images` only for prechecks. Verify both IPA checksums.
- **Redfish** — Reapply the temporary provider bridge address after a reboot. Restrict the emulator to the management interface and the trimmed target UUID. Verify exactly one system from the controller. Keep it running through release, then stop it.
- **Ironic** — Use the system-scoped profile for hardware management. Keep project scope for networking, images and servers. Cleaning can erase the target disk.
- **Nova** — The first bare-metal request had no Placement candidates. A later check found free custom capacity and the retry succeeded. The cause remains unconfirmed. Verify a matching allocation candidate before retrying.
- **UEFI** — [Fix #21](https://github.com/labonsky/cloud-lab/pull/21) covers both Debian cloud guests. Repeated reboot events explained the SSH failure. Rebuilding the disposable guest worked and erased its old disk.
- **K3s** — The first connection was refused. Use bounded retries and verify the response body and stable Service address after each rollout and pod replacement.
- Resume at the failed step. Check real state after a timeout. Avoid printing generated credentials.

## Documentation workflow

- Edit public Markdown in the private documentation repository. Preserve front matter and update the UTC modification date.
- Wiki.js pulls from main. Check a changed sentence as a guest after the pull. Body edits need no sidebar refresh. Before adding, moving, deleting or retitling pages, update the local helper while preserving its settings. Follow the [sidebar guide](https://labonsky.com/applications/wikijs/github-integration#refresh-the-sidebar).
- Keep credentials, infrastructure identifiers and operational state private.

## Repositories

- [basalt-cloud-lab](https://github.com/labonsky/basalt-cloud-lab) — standalone DeepSeek inference on both GPUs, separate from bootstrap.
- [check-cloud-lab](https://github.com/labonsky/check-cloud-lab) — read-only host audit. Run `sudo -v` then `./check-cloud-lab.py` as the regular user.
- [bootstrap-cloud-lab](https://github.com/labonsky/bootstrap-cloud-lab) — host setup, Fish, tools and boot settings.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensors, DKMS and kernel headers.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — NVIDIA driver, CUDA Toolkit and boot-time GPU limits.
- [network-fixes-cloud-lab](https://github.com/labonsky/network-fixes-cloud-lab) — MAC naming, 10 GbE support, active-backup bonding and recovery.
- [bios-cloud-lab](https://github.com/labonsky/bios-cloud-lab) — firmware settings for virtualization.
- [virtualization-cloud-lab](https://github.com/labonsky/virtualization-cloud-lab) — KVM, libvirt and guest SSH key setup.
- [lifecycle-cloud-lab](https://github.com/labonsky/lifecycle-cloud-lab) — park, start and inspect the completed lab.
- [cloud-lab](https://github.com/labonsky/cloud-lab) — OpenStack, operations, bare metal, then Kubernetes.
- [handover-cloud-lab](https://github.com/labonsky/handover-cloud-lab) — replace this handover each session. Git retains prior versions.

## Working rules

- Follow [AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md). For lab exercises, work only on the lab host and its guests.
- Keep one Debian machine, one configuration and one installation path.
- Pin each `<repository>-setup.sh` by commit and SHA-256 in `bootstrap.sh`. After squash merges, refresh dependent pins, the bootstrap README checksum and the checker’s baseline and staged file hashes.
- Use one Fish block per exercise when practical. Switch to Bash where specified.
- Explain changes and rollback first. Discuss architecture changes before implementation.
- Create guests only as needed. Defer advanced GitOps, offline deployment and monitoring.
- Review and squash-merge changes. Verify the default branch. Avoid timeline estimates.
- Record verified lab results in the owning project. Keep credentials, private host details, logs and state out of Git.
