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
- On 30 December 2026, [checker #10](https://github.com/labonsky/check-cloud-lab/pull/10), tied to [bootstrap #31](https://github.com/labonsky/bootstrap-cloud-lab/pull/31), passed 113 live checks with zero warnings or failures (no staging on the existing install), plus 13 isolated marker and digest cases.
- The [30 December 2026 Operational Validation record](https://labonsky.com/infrastructure/cloud-lab/operational-validation-2026-12-30) covers separate CPU and GPU loads, recovery on isolated copies and a managed cloud start and return to park. These runs were outside the regular host check.
- On 29 December 2026, [checker #8](https://github.com/labonsky/check-cloud-lab/pull/8) and [#9](https://github.com/labonsky/check-cloud-lab/pull/9) were verified with 113 passing live checks without warnings or failures. The checker verifies the exact managed bond block, duplicate declarations, the private model library route and cooling recovery state. Recheck after changes.

## Cooling recovery

- Before bootstrap, enable tailnet HTTPS and leave port `28443` free or keep the existing private model library route. Check the [installation prerequisites](https://github.com/labonsky/bootstrap-cloud-lab#prerequisites).
- Follow [interrupted cooling setup](https://github.com/labonsky/bootstrap-cloud-lab#interrupted-cooling-setup). Only a fresh install with unchanged saved settings resumes automatically after configuration. [Fancontrol #12](https://github.com/labonsky/fancontrol-cloud-lab/pull/12) rechecks the baseline before replacement, creates a private archive without overwriting an earlier backup, attempts rollback on handled `HUP`/`INT`/`TERM` during replacement and refuses to run again after `attempted`. For `manual`, a failed boot marked `attempted` or a hard interruption, inspect the journal and live settings and complete manual recovery before acknowledging it. Never rearm a failed job or overwrite later settings.
- On 29 December 2026 UTC, an isolated CoolerControl 5.2.1 test of [fancontrol #12](https://github.com/labonsky/fancontrol-cloud-lab/pull/12) restored from six staged files and rolled back to matching file hashes with real sensor readings, leaving live settings and the daemon process unchanged.
- [Bootstrap #28](https://github.com/labonsky/bootstrap-cloud-lab/pull/28) added resumable staging. [Bootstrap #29](https://github.com/labonsky/bootstrap-cloud-lab/pull/29) pinned [fancontrol #11](https://github.com/labonsky/fancontrol-cloud-lab/pull/11). The driver reports decimal GPU temperatures. An isolated test on 29 December 2026 resumed after a simulated CUDA interruption, used real sensor readings and CoolerControl to restore the snapshot, then rolled back to matching file hashes. The test left live settings untouched and did not reinstall or reboot the host.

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
