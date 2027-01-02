# LAB host context

[Shared LAB context](README.md) · [MCP access](mcp.md) · [OpenStack lab](openstack.md) · [Basalt](basalt.md)

## Setup and verification

Use the regular account on the physical Debian 13 host. Check the live configuration and the checkout’s branch, revision and local changes before updating anything. The [bootstrap repository](https://github.com/labonsky/bootstrap-cloud-lab) describes the installation, Fish environment, tools, boot settings and rollback. Use the affected component’s procedure for maintenance.

Run the [read-only host audit](https://github.com/labonsky/check-cloud-lab) with the regular user’s environment. The checker uses non-interactive sudo for protected reads and refuses to run as root.

```bash
cd ~/projects/check-cloud-lab && ./check-cloud-lab.py
```

- Inspect the summary and any warnings. Exit 0 means all checks passed, 1 means failure and 2 means warnings or skipped checks. If privileged reads are unavailable, the checker can still run with reduced coverage.
- Bootstrap includes the Debian Fish profile and creates the Fastfetch layout only if missing. Keep personal overrides in `config.fish`. The host audit verifies GPU support and the temperature source independently of display preferences.
- Check the login environment before diagnosing PATH or editor failures. After group changes, verify from a fresh login. The audit does not test failover or measure GPU clocks under load.
- Use a new Zellij session after a group change. An existing session retains its previous groups.
- The [validation record](https://labonsky.com/infrastructure/cloud-lab/operational-validation-2026-12-30) covers past load and recovery checks outside the host audit.

## Cooling recovery

- Check the [bootstrap prerequisites](https://github.com/labonsky/bootstrap-cloud-lab#prerequisites) before setup.
- After a fresh install and reboot, keep the host idle until both GPUs and the fan controller are visible. Follow the [manual CoolerControl restore](https://github.com/labonsky/fancontrol-cloud-lab#manual-restore-on-labonsky-lab) to back up the current settings, apply the saved profiles and verify live curves, calibration, fan speeds and temperatures before workloads.
- Leave working profiles in place. The current bootstrap leaves any old restore job untouched. Resolve an unfinished job with the earlier instructions linked in the cooling guide before continuing.

## Installer dependencies

- Documentation-only changes leave the installer pins in place. Compare the pinned files and their digests before treating a newer repository tip as drift.
- Trace the affected installer in `bootstrap.sh`. Pin each `<repository>-setup.sh` and the [dashboard installer](https://github.com/labonsky/models-cloud-lab/blob/main/install.sh) by the merged commit and the installer’s SHA-256 digest.
- Merge the component first. Refresh its bootstrap pin and digest, recalculate the bootstrap README checksum, then update the checker’s bootstrap reference. Verify the merged revisions and live files separately.
- [Bootstrap](https://github.com/labonsky/bootstrap-cloud-lab/blob/fd3aec6d7fb42337018805e83b75327c489fcd01a27493d5dfafd08f5057d413/bootstrap.sh) pins the cooling and dashboard installers. The [host checker](https://github.com/labonsky/check-cloud-lab/blob/4a835bd541bbb38386a7243233b01c183bb34f6ae69f7a78fca9dea95c3925a0/check-cloud-lab.py) checks live cooling and the private dashboard endpoint. Review upstream helper scripts before refreshing pins.

## Hardware and virtualization

- [bios-cloud-lab](https://github.com/labonsky/bios-cloud-lab) — firmware settings for virtualization.
- [network-fixes-cloud-lab](https://github.com/labonsky/network-fixes-cloud-lab) — MAC naming, 10 GbE support, active-backup bonding and recovery.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensors, DKMS and kernel headers. The three connected channels have [calibration data](https://github.com/labonsky/fancontrol-cloud-lab/pull/10). Sustained load testing is separate.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — NVIDIA driver, CUDA Toolkit and boot-time GPU limits.
- [virtualization-cloud-lab](https://github.com/labonsky/virtualization-cloud-lab) — KVM, libvirt and guest SSH key setup.
