# handover-cloud-lab

## Next session · 26 December 2026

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

- Debian 13 host audit reported **108 passed, 0 warnings, 0 failures**. Earlier counts are superseded.
- `cloud01` runs with UEFI, 12 vCPUs, 64 GiB RAM, nested KVM and working networking. The earlier boot loop is resolved.
- Active-backup bond with 10 GbE primary and 5 GbE standby. Tailscale SSH and Zellij reattachment verified.
- Both RTX 5090s showed persistence enabled and 400 W each. The service successfully requested 180–2400 MHz. Clock behavior under load remains unmeasured.
- A clean rebuild and first-boot cooling restore remain unverified.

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
- [cloud-lab](https://github.com/labonsky/cloud-lab) — OpenStack, operations, bare metal, then Kubernetes.
- [handover-cloud-lab](https://github.com/labonsky/handover-cloud-lab) — replace this handover each session. Git retains prior versions.

## Working rules

- Follow [AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md). For lab exercises, work only on the lab host and its guests.
- Keep one Debian machine, one configuration and one installation path.
- Pin each `<repository>-setup.sh` by commit and SHA-256 in `bootstrap.sh`. Refresh the README checksum when it changes.
- Use one Fish block per exercise when practical. Switch to Bash where specified.
- Explain changes and rollback first. Discuss architecture changes before implementation.
- Create guests only as needed. Defer advanced GitOps, offline deployment and monitoring.
- Prefer squash merges. Avoid timeline estimates.
- Record verified lab results in the owning project. Keep credentials, private host details, logs and state out of Git.

