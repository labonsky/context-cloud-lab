# OpenStack lab context

[Shared LAB context](README.md) · [MCP access](mcp.md) · [Cloud lab](https://github.com/labonsky/cloud-lab) · [Lifecycle commands](https://github.com/labonsky/lifecycle-cloud-lab)

Manage the existing deployment. Preserve the guests, disks, SSH keys, private configuration and Horizon instance `first-vm`. Apply [cloud-lab/AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md) when working in that repository. Its guest and disk protections apply throughout cloud operations.

## Park and restart

Check current state on the physical host through MCP as the regular libvirt user. Run the lifecycle script without sudo.

```bash
bash ~/projects/lifecycle-cloud-lab/lifecycle.sh status
```

- Check both `cloud-lab` and `lifecycle-cloud-lab` under `~/projects`. Keep them compatible when updating. Inspect local changes before pulling. The scripts share host definitions, private files and virtual environments. After code changes, run `python3 -m unittest` in the affected checkout and verify live behavior separately.
- Run a power transition only within the authorized task. Check for active work before stopping guests. Stop [Basalt](basalt.md) before starting the cloud. Leave `bm01` off and available to Ironic. Do not bypass ownership, server count or disk checks.
- For a transition, replace `status` with `park` or `start`. Use a [detached job](mcp.md#long-operations-and-recovery) on LAB that allows the Redfish emulator to outlive the startup script. Monitor the job to completion. Both transitions require reliable lookup status before power or bridge decisions, and unknown emulator status blocks them.
- `park` requires a successful Ironic query returning `available` on the running controller. A timeout or nonzero exit blocks shutdown even if the command printed that state. After a successful check, `park` stops `first-vm` through Nova, shuts down `cloud01` and `k8s01` gracefully and stops the matching emulator. Lab networks remain up.
- `start` launches the restricted emulator and requires one matching PID owning the management listener, starts `cloud01` and `k8s01`, waits for Kolla, checks the Neutron gateway and `prov0` on `br-ex`, restores the temporary bridge address, starts `first-vm` and checks K3s.

### Verify the outcome

Read the [built-in final report](https://github.com/labonsky/lifecycle-cloud-lab/blob/main/lifecycle.sh#L305-L318) from `start` or `park`. A successful transition with a clean report completes verification. Inspect warnings even on exit 0. Use the matching read-only command below for a missing or unclear report, troubleshooting or a later state check. Exit 1 indicates failure and 2 means invalid arguments.

| Expected state | Run on LAB |
|---|---|
| Parked | `bash ~/projects/lifecycle-cloud-lab/lifecycle.sh verify park` |
| Running | `bash ~/projects/lifecycle-cloud-lab/lifecycle.sh verify start` |

On timeout, inspect the job and state before any retry. Follow [verification and recovery](https://labonsky.com/infrastructure/cloud-lab/virtualization#verify-the-lab-state). Do not rebuild, force off a VM or rerun deployment to resume. Never print generated credentials.

## Troubleshooting and repeat runs

- **Cold start** — Use the last blocked check and controller logs. Check Kolla units, nonlocal binding, the VIP and database listener before retrying. Nova ACTIVE alone cannot establish guest login.
- **Kolla deployment** — For a [Galaxy outage](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md#galaxy-outage), the deployment retry uses `host/openstack.sh --bundled-collections`. Restore `ANSIBLE_COLLECTIONS_PATH` in new controller shells. Use `--use-test-images` only for prechecks.
- **Redfish** — During managed operation, keep the emulator running until `park`. For [standalone provisioning](https://github.com/labonsky/cloud-lab/blob/main/docs/03-ironic.md), check both IPA digests, the temporary bridge address after reboot, the management-only listener and the trimmed UUID allowlist. Verify exactly one system from the controller. Stop only the standalone emulator after release.
- **Ironic and Nova** — Use system scope for hardware management and project scope for networking, images and servers. Check for a matching Placement candidate before retrying a failed allocation. One transient failure remains unexplained. Cleaning can erase the target disk. Rebuilding `bm01` is refused ([cloud #35](https://github.com/labonsky/cloud-lab/pull/35)). Follow the [Ironic guide](https://github.com/labonsky/cloud-lab/blob/main/docs/03-ironic.md) to retire `bm01` in Ironic, stop the emulator and preserve the old allowlist off-path before deleting in the canonical checkout, then re-enroll with the new UUID and allowlist.
- **Missing VM definition** — If libvirt has no definition and a disk or seed remains, [cloud #33](https://github.com/labonsky/cloud-lab/pull/33) blocks creation, deletion and rebuild. Preserve the files and original backing image. Establish ownership and recover the definition before retrying. Empty files and dangling symlinks are protected too.
- **Deletion and rebuild** — [Cloud #35](https://github.com/labonsky/cloud-lab/pull/35) requires every path slated for removal to appear in both the current and saved media lists. Even a stray `bm01` seed blocks the operation. Inspect and preserve orphaned files first. Deletion and rebuild were simulated.
- **Network checks** — #35 also requires a unique network and subnet with the expected ownership and lab CIDR. This was confirmed live during the 30 December 2026 cycle, without a provisioning run.
- **Debian backing image** — Save the original image and its SHA-512 checksum with the disk backups. If it is missing or empty while either Debian overlay exists, keep running guests up and recover the exact original. The latest image can change under the same filename.
- **Guest boot** — Verify matching SSH key fingerprints and [UEFI configuration](https://github.com/labonsky/cloud-lab/pull/21). Repeated reboot events explained an earlier SSH failure. Rebuilding erases the guest disk.
- **K3s** — [Cloud #35](https://github.com/labonsky/cloud-lab/pull/35) locks the install script to a release tag and digest. Allow bounded retries on initial connection refusal. Verify the response body and stable Service address after a rollout or pod replacement.

## Verification record

- On 30 December 2026, merged [cloud #35](https://github.com/labonsky/cloud-lab/pull/35) (`d7648a0c`) and [lifecycle #12](https://github.com/labonsky/lifecycle-cloud-lab/pull/12) (`d1d82245`) passed 46 and 28 unit tests. A live cycle passed `start` (20/20), immediate and settled `verify start` (20/20 each), `park` (7/7) and `verify park` (6/6) without warnings. Verified `bm01` was `available`, unassigned and matched its UUID across Redfish and Ironic. All guests were off at the end. UUIDs, saved media paths and the backing image SHA-512 were unchanged.
- On 29 December 2026, [cloud #32](https://github.com/labonsky/cloud-lab/pull/32) protected the shared base image and [lifecycle #10](https://github.com/labonsky/lifecycle-cloud-lab/pull/10) enforced Ironic exit status. All 61 unit tests passed. A live cycle passed startup and running verification (20 checks each), park (7) and parked verification (6) without warnings. The base SHA-512 was unchanged. All three guests and Redfish were off at the end. Missing disks and failed queries were tested in isolation.
- On 27 December 2026, three graceful cycles verified [persistence](https://github.com/labonsky/cloud-lab/pull/26), [readiness](https://github.com/labonsky/lifecycle-cloud-lab/pull/4) and [lifecycle #6](https://github.com/labonsky/lifecycle-cloud-lab/pull/6). At `78c366b` with `cloud-lab` at `2697873`, park passed 7 checks, offline verification 6 and the running checks 20 each. All 59 unit tests passed. Delayed readiness was simulated. Power loss, a real proxy failure with this revision and guest login during lifecycle checks remain untested.
- Deployment and recovery guides cover [OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md), [Terraform](https://github.com/labonsky/cloud-lab/blob/main/docs/02-operations.md), [Ironic](https://github.com/labonsky/cloud-lab/blob/main/docs/03-ironic.md) and [K3s](https://github.com/labonsky/cloud-lab/blob/main/docs/04-kubernetes.md). See the [original verification results](https://github.com/labonsky/context-cloud-lab/blob/785c199298fac88e6a8f50800f36e68acc9f09b85db064448589f12e898f2abf/openstack.md) for the completed work. The archived alternatives remain unverified.
