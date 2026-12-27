# handover-cloud-lab

## Next session · 27 December 2026

- [Project 1](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) is complete. The Debian serial login prompt confirmed the first instance boot.
- [Project 2](https://github.com/labonsky/cloud-lab/blob/main/docs/02-operations.md) is complete. Scheduling recovered, the replacement passed the guest check and Terraform reported no drift. Cleanup removed only the test instance. The Horizon instance remained ACTIVE.
- Continue [Project 3](https://github.com/labonsky/cloud-lab/blob/main/docs/03-ironic.md) with Ironic, Redfish and PXE. Keep the existing deployment. Both IPA checksums passed and the Ironic configuration is staged. Kolla prechecks passed with the bundled collection path and `--use-test-images`. Restore the guide’s export in each new shell. Next run the deployment without the precheck flag.

## Documentation workflow

- Edit public Markdown in the private documentation repository. Preserve front matter and update the UTC modification date.
- Wiki.js pulls from main. Body edits need no sidebar refresh. For page moves or additions, follow the [sidebar guide](https://labonsky.com/applications/wikijs/github-integration#refresh-the-sidebar).
- Keep credentials, infrastructure identifiers and operational state private.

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

