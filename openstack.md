# OpenStack lab context

[Shared LAB context](README.md) · [Cloud lab](https://github.com/labonsky/cloud-lab) · [Lifecycle commands](https://github.com/labonsky/lifecycle-cloud-lab)

All four core projects are complete. Inspect existing resources before repeating any setup and create guests only as needed. The archived exercises are optional and unverified. Defer advanced GitOps, offline deployment and monitoring.

## Park and restart

Check the current state on the physical host as the regular libvirt user.

```fish
bash ~/projects/lifecycle-cloud-lab/lifecycle.sh status
```

- Replace `status` with `park` or `start` as needed. Save work before stopping guests.
- Update `cloud-lab` and `lifecycle-cloud-lab` together. Startup reads the provider prefix from the host script and checks the Neutron gateway and bridge port before restoring the address.
- The lifecycle command expects the completed single-instance lab. Leave the bare-metal target off and available. Keep the existing guest definitions, disks, SSH access and private configuration.
- After a transition, inspect PASS/WARN/FAIL. Repeat `bash ~/projects/lifecycle-cloud-lab/lifecycle.sh verify start` or use `verify park` for an offline check. [Verification and recovery](https://labonsky.com/infrastructure/virtualization#verify-the-lab-state) explains the exit codes and resource measurements.
- On timeout, inspect the current state before retrying. Do not rebuild to resume.

### Lifecycle verification · 27 December 2026

- Three unassisted cycles verified [persistence](https://github.com/labonsky/cloud-lab/pull/26), [readiness](https://github.com/labonsky/lifecycle-cloud-lab/pull/4) and [PR #6](https://github.com/labonsky/lifecycle-cloud-lab/pull/6). The lifecycle commands are ready for normal use.
- **Verified revisions** — `lifecycle-cloud-lab` at `78c366b` with `cloud-lab` at `2697873`. Park passed 7 checks and offline verification passed 6. The baseline, cold start and both follow-up checks each passed 20. No warnings, failures or startup stderr. All 59 unit tests passed.
- **Coverage** — The live container check passed immediately. Tests and simulations covered delayed readiness. A real proxy failure with this revision, power loss and guest login remain untested.

## Troubleshooting and repeat runs

- **Host** — Bootstrap and the checker now compare guest SSH key fingerprints. Restore a matching pair before creating a guest. Rebuilding erases its disk.
- **Kolla** — For a [Galaxy outage](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md#galaxy-outage), retry with `host/openstack.sh --bundled-collections`. Restore `ANSIBLE_COLLECTIONS_PATH` in new controller shells. Use `--use-test-images` only for prechecks. Verify both IPA checksums.
- **Redfish** — Reapply the temporary provider bridge address after a reboot. Restrict the emulator to the management interface and the trimmed target UUID. Verify exactly one system from the controller. Keep it running through release, then stop it.
- **Ironic** — Use the system-scoped profile for hardware management. Keep project scope for networking, images and servers. Cleaning can erase the target disk.
- **Nova** — The first bare-metal request had no Placement candidates. A later check found free custom capacity and the retry succeeded. The cause remains unconfirmed. Verify a matching allocation candidate before retrying.
- **UEFI** — [Fix #21](https://github.com/labonsky/cloud-lab/pull/21) covers both Debian cloud guests. Repeated reboot events explained the SSH failure. Rebuilding the disposable guest worked and erased its old disk.
- **K3s** — The first connection was refused. Use bounded retries and verify the response body and stable Service address after each rollout and pod replacement.
- Resume at the failed step. Check real state after a timeout. Avoid printing generated credentials.

## Project milestones · 27 December 2026

1. [OpenStack deployment](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) — The Debian serial login prompt confirmed the first instance boot.
2. [Operations and Terraform](https://github.com/labonsky/cloud-lab/blob/main/docs/02-operations.md) — Scheduling recovered, the replacement passed the guest check and Terraform reported no drift. Cleanup removed only the test instance. The Horizon instance remained ACTIVE.
3. [Ironic bare metal](https://github.com/labonsky/cloud-lab/blob/main/docs/03-ironic.md) — Redfish and PXE provisioned Debian. SSH and cloud-init verified the guest. Release returned the node to `available` and preserved the original Horizon instance.
4. [Kubernetes with K3s](https://github.com/labonsky/cloud-lab/blob/main/docs/04-kubernetes.md) — The K3s API returned `v1 → v2 → v1`. A new pod served v1 at the same Service address. Cleanup removed the test Service and Deployment.
