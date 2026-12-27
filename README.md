# handover-cloud-lab

## Next session · 27 December 2026

- **Start with a hands-on virtualization walkthrough.** The Debian host and `cloud01` are already operational. Do not recreate the guest or run the OpenStack installer during the walkthrough.
- Read [the lab rules](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md), [Virtualization](https://labonsky.com/infrastructure/virtualization) and [the OpenStack service map](https://labonsky.com/infrastructure/openstack). Both guides already exist.
- First exercise on the host, as the regular user in Fish. Inspect the running guest without changing it.

```fish
virsh -c qemu:///system dominfo cloud01
and virsh -c qemu:///system domblklist cloud01 --details
and virsh -c qemu:///system domiflist cloud01
```

- Trace AMD-V and nested KVM, QEMU, libvirt and UEFI. Distinguish the IOMMU’s role in device isolation from CPU virtualization.
- Follow the qcow2 backing chain and cloud-init seed. Trace management and provider NICs through their bridges. Verify guest boot, initialization and KVM access from inside the guest.
- Compare observations with the published guide. Explain what each check proves and record only verified findings. Keep host and guest commands separate.
- **Later milestone** — [Project 1](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) uses Kolla-Ansible to deploy OpenStack, then Horizon to boot `first-vm`. Skip the guest creation step. OpenStack has not been installed.

## Verified host baseline

- The Debian 13 host audit before the merges reported **108 passed, 0 warnings, 0 failures**. The updated checker has not yet been run on the host.
- `cloud01` runs with UEFI, 12 vCPUs, 64 GiB RAM, nested KVM and working networking. The earlier boot loop is resolved. The inactive domain XML confirms persistent EFI boot with OVMF and per-guest NVRAM.
- Active-backup bond with 10 GbE primary and 5 GbE standby. Tailscale SSH and Zellij reattachment verified.
- Both RTX 5090s showed persistence enabled and 400 W each. The service successfully requested 180–2400 MHz. Clock behavior under load remains unmeasured.
- A clean rebuild and first-boot cooling restore remain unverified.

## Maintenance · 27 December 2026

- Five PRs were squash-merged. All five `main` branches matched the reviewed changes. No host or guest changes were applied.
- [Cloud #12](https://github.com/labonsky/cloud-lab/pull/12) stops deletion if the guest cannot be stopped and corrects route and boot checks. All 28 unit tests passed.
- [Networking #11](https://github.com/labonsky/network-fixes-cloud-lab/pull/11) rejects extra DHCP options before migration. [Cooling #9](https://github.com/labonsky/fancontrol-cloud-lab/pull/9) preserves settings added after staging.
- [Bootstrap #20](https://github.com/labonsky/bootstrap-cloud-lab/pull/20) pins both squash commits. [Checks #1](https://github.com/labonsky/check-cloud-lab/pull/1) tightens bond and cooling checks and tracks bootstrap `3bdc7637`. All installer and cooling checksums matched.
- Updated the bootstrap and Project 1 instructions. Verified all eight revised Wiki.js articles on the public site. No sidebar refresh was needed.

## Documentation workflow

- The BookStack migration is complete. [Wiki.js](https://labonsky.com/applications/wikijs) serves the public documentation. Edit public Markdown in the private documentation repository on `main`. Wiki.js pulls from Git automatically.
- The six sections are Linux, Networking, Infrastructure, Applications, Security and Hardware. Networking and security decisions belong in their own sections. Link to them from application guides.
- Preserve front matter, creation dates, native diagram blocks and root-relative links. Update the UTC modification date. Git deletions propagate to the wiki.
- **Body-only changes need no sidebar run.** For new, renamed, moved or deleted pages, update index links and follow [Refresh the sidebar](https://labonsky.com/applications/wikijs/github-integration#refresh-the-sidebar) after the pull. The first run verified nine menus and the public sidebar was checked in a browser.
- Sidebar updates are manual. No recurring timer is installed. Use a temporary Wiki.js system API key with `manage:sites` at the local prompt. The GitHub read token and Wiki.js personal tokens cannot replace it. The script prints the rollback command before writing.
- Keep automatic menu insertion disabled to avoid exposing draft titles. Keep private operations, credentials and real infrastructure identifiers out of public guides. No VPS work is required for the lab exercise.

## Repositories

- [check-cloud-lab](https://github.com/labonsky/check-cloud-lab) — read-only host audit. Run `sudo -v` then `./check-cloud-lab.py` as the regular user.
- [bootstrap-cloud-lab](https://github.com/labonsky/bootstrap-cloud-lab) — host setup, Fish, tools and boot settings.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensors, DKMS and kernel headers.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — NVIDIA driver, CUDA Toolkit and boot-time GPU limits.
- [network-fixes-cloud-lab](https://github.com/labonsky/network-fixes-cloud-lab) — MAC naming, 10 GbE support, active-backup bonding and recovery.
- [bios-cloud-lab](https://github.com/labonsky/bios-cloud-lab) — firmware settings for virtualization.
- [virtualization-cloud-lab](https://github.com/labonsky/virtualization-cloud-lab) — KVM, libvirt and guest SSH key setup.
- [cloud-lab](https://github.com/labonsky/cloud-lab) — OpenStack, operations, bare metal, then Kubernetes.
- [handover-cloud-lab](https://github.com/labonsky/handover-cloud-lab) — replace this handover each session. Git retains prior versions.

## Working rules

- Follow [AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md). For lab exercises, work only on the lab host and its guests.
- Keep one Debian machine, one configuration and one installation path.
- Pin each `<repository>-setup.sh` by commit and SHA-256 in `bootstrap.sh`. After squash merges, refresh dependent pins, the bootstrap README checksum and the checker’s baseline and staged file hashes.
- Use one Fish block per exercise when practical. Switch to Bash where specified.
- Explain changes and rollback first. Discuss architecture changes before implementation.
- Create guests only as needed. Defer advanced GitOps, offline deployment and monitoring.
- Prefer squash merges. Avoid timeline estimates.
- Record verified lab results in the owning project. Keep credentials, private host details, logs and state out of Git.

