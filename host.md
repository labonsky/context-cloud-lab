# LAB host context

[Shared LAB context](README.md) · [MCP access](mcp.md) · [OpenStack lab](openstack.md) · [Basalt](basalt.md)

## Setup and verification

Use the regular account on the physical Debian 13 host. Check the live configuration and the checkout’s branch, revision and local changes before updating anything. The [bootstrap repository](https://github.com/labonsky/bootstrap-cloud-lab) describes the installation, Fish environment, tools, boot settings and rollback. Use the affected component’s procedure for maintenance.

Run the [read-only host audit](https://github.com/labonsky/check-cloud-lab) with the regular user’s environment. The checker uses non-interactive sudo for protected reads and refuses to run as root.

```bash
cd ~/projects/check-cloud-lab && ./check-cloud-lab.py
```

- Inspect the summary and any warnings. Exit 0 means all checks passed, 1 means failure and 2 means warnings or skipped checks. If privileged reads are unavailable, the checker can still run with reduced coverage.
- Check the login environment before diagnosing PATH or editor failures. After group changes, verify from a fresh login. The audit does not test failover or measure GPU clocks under load.
- On 29 December 2026, [checker #8](https://github.com/labonsky/check-cloud-lab/pull/8) and [#9](https://github.com/labonsky/check-cloud-lab/pull/9) were verified with 113 passing live checks without warnings or failures. The checker verifies the exact managed bond block, duplicate declarations, the private model library route and cooling recovery state. Recheck after changes.

## Cooling recovery

- Before bootstrap, enable tailnet HTTPS and leave port `28443` free or keep the existing private model library route. Check the [installation prerequisites](https://github.com/labonsky/bootstrap-cloud-lab#install).
- Follow [interrupted cooling setup](https://github.com/labonsky/bootstrap-cloud-lab#interrupted-cooling-setup). Only a fresh install with unchanged saved settings resumes automatically after configuration. For `manual` or a failed boot marked `attempted`, inspect the journal and complete manual recovery before acknowledging it. Never rearm a failed job or overwrite later settings.
- [Bootstrap #28](https://github.com/labonsky/bootstrap-cloud-lab/pull/28) added resumable staging. [Bootstrap #29](https://github.com/labonsky/bootstrap-cloud-lab/pull/29) pins [fancontrol #11](https://github.com/labonsky/fancontrol-cloud-lab/pull/11). The driver reports decimal GPU temperatures. An isolated test on 29 December 2026 resumed after a simulated CUDA interruption, used real sensor readings and CoolerControl to restore the snapshot, then rolled back to matching file hashes. The test left live settings untouched and did not reinstall or reboot the host.

## Installer dependencies

- Documentation-only changes leave the installer pins in place. Compare the pinned files and their digests before treating a newer repository tip as drift.
- Trace the affected installer in `bootstrap.sh`. Pin each `<repository>-setup.sh` and the [dashboard installer](https://github.com/labonsky/models-cloud-lab/blob/main/install.sh) by the merged commit and the installer’s SHA-256 digest.
- Merge the component first. Refresh its bootstrap pin and digest, recalculate the bootstrap README checksum, then update the checker’s baseline and affected staged file hashes. Verify the merged revisions and live files separately.

## Hardware and virtualization

- [bios-cloud-lab](https://github.com/labonsky/bios-cloud-lab) — firmware settings for virtualization.
- [network-fixes-cloud-lab](https://github.com/labonsky/network-fixes-cloud-lab) — MAC naming, 10 GbE support, active-backup bonding and recovery.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensors, DKMS and kernel headers. The three connected channels have [calibration data](https://github.com/labonsky/fancontrol-cloud-lab/pull/10). Sustained load testing is separate.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — NVIDIA driver, CUDA Toolkit and boot-time GPU limits.
- [virtualization-cloud-lab](https://github.com/labonsky/virtualization-cloud-lab) — KVM, libvirt and guest SSH key setup.
