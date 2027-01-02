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
- Use a new Zellij session after a group change. An existing session retains its previous groups.
- The [validation record](https://labonsky.com/infrastructure/cloud-lab/operational-validation-2026-12-30) covers past load and recovery checks outside the host audit.

## Cooling recovery

- Check the [bootstrap prerequisites](https://github.com/labonsky/bootstrap-cloud-lab#prerequisites) before setup.
- Follow [interrupted cooling setup](https://github.com/labonsky/bootstrap-cloud-lab#interrupted-cooling-setup) for unfinished installs and [CoolerControl recovery](https://github.com/labonsky/fancontrol-cloud-lab#coolercontrol-config-backup) for the saved settings. Never rearm a failed job or overwrite later changes. Check live curves, temperatures and fan speeds before acknowledging recovery.

## Installer dependencies

- Documentation-only changes leave the installer pins in place. Compare the pinned files and their digests before treating a newer repository tip as drift.
- Trace the affected installer in `bootstrap.sh`. Pin each `<repository>-setup.sh` and the [dashboard installer](https://github.com/labonsky/models-cloud-lab/blob/main/install.sh) by the merged commit and the installer’s SHA-256 digest.
- Merge the component first. Refresh its bootstrap pin and digest, recalculate the bootstrap README checksum, then update the checker’s baseline and affected staged file hashes. Verify the merged revisions and live files separately.
- [Bootstrap #34](https://github.com/labonsky/bootstrap-cloud-lab/pull/34) pins the Codex helper, [fancontrol #12](https://github.com/labonsky/fancontrol-cloud-lab/pull/12) and [model dashboard #9](https://github.com/labonsky/models-cloud-lab/pull/9). [Checker #12](https://github.com/labonsky/check-cloud-lab/pull/12) retains the local library and private endpoint checks. The dashboard queries LAB and Warm only. An unavailable Warm mount leaves LAB inventory accessible. Fancontrol #12 checks the CoolerControl repository script’s checksum. Review helper scripts before refreshing their pins and track releases separately.
- On 30 December 2026 the downloads for all five component installers and seven cooling files matched the pinned Git content and digests. The host kept its existing installation.

## Hardware and virtualization

- [bios-cloud-lab](https://github.com/labonsky/bios-cloud-lab) — firmware settings for virtualization.
- [network-fixes-cloud-lab](https://github.com/labonsky/network-fixes-cloud-lab) — MAC naming, 10 GbE support, active-backup bonding and recovery.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensors, DKMS and kernel headers. The three connected channels have [calibration data](https://github.com/labonsky/fancontrol-cloud-lab/pull/10). Sustained load testing is separate.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — NVIDIA driver, CUDA Toolkit and boot-time GPU limits.
- [virtualization-cloud-lab](https://github.com/labonsky/virtualization-cloud-lab) — KVM, libvirt and guest SSH key setup.
