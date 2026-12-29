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
- On 29 December 2026, the live audit passed 113 checks with no warnings or failures after aligning the `~/projects/bootstrap-cloud-lab` and `~/projects/network-fixes-cloud-lab` checkouts with their GitHub names and default branches. No installer ran. Recheck after changes.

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
