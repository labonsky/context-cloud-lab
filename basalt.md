# Basalt context

[Shared LAB context](README.md) · [Launcher](https://github.com/labonsky/basalt-cloud-lab) · [Dashboard](https://github.com/labonsky/models-cloud-lab)

## Local inference

[Local AI on Wiki.js](https://labonsky.com/local-ai) is the source of truth for both models. Keep operational instructions and measurements there. The standalone launcher runs DeepSeek or Mistral on both GPUs independently of host bootstrap.

- [Operating guide](https://labonsky.com/local-ai/basalt) covers installation, switching, Tailscale access, troubleshooting and verification history.
- [Model library](https://labonsky.com/local-ai/model-library) is live over tailnet HTTPS on port `28443`. It stays online while inference is stopped. Use the private DNS name from `sudo tailscale serve status`.
- [Check the inventory before each model download](#model-download-checks) and verify dashboard discovery afterward.
- [DeepSeek benchmarks](https://labonsky.com/local-ai/deepseek) and [Mistral benchmarks](https://labonsky.com/local-ai/mistral) preserve the test conditions and limitations.

## Model selection

- **Keep DeepSeek STQ 3.250 in split mode.** It led both benchmark suites with no expert spill to NVMe. The tests did not compare answer quality.
- If native MXFP4 is required, prefer split for throughput. Peer mode reduced spill but slowed generation. Verify placement after startup. The planner predicted zero spill, yet both peer starts left experts on NVMe.
- **28 December 2026** — STQ split was restored with 1M context and direct Engram reads. Authenticated health and inference checks passed locally and via the Tailscale address from the lab host.
- Check live status before switching models or starting cloud guests. Run one model at a time.
- **29 December 2026** — Both launcher profiles started in separate runs. Mistral answered an authenticated local chat request. The benchmarks predate the launcher. Remote Mistral chat from a second device remains unverified.

## Engine upgrade · 29 December 2026

- [Launcher #9](https://github.com/labonsky/basalt-cloud-lab/pull/9) pins v0.12.0. Claude Code ran with `--effort high`, installed the engine alongside v0.11.0 using the staging helper and changed only the launcher version. Independent checks matched the release digest and 319 packaged files. Both GPUs passed `basalt doctor`.
- Mistral tensor and DeepSeek STQ split each passed authenticated health and chat on loopback and the host’s own Tailscale address. The dashboard identified each pack. The key, model inventory and Serve configuration were preserved. Both models stopped and the guests stayed parked.
- [Upgrade and rollback](https://labonsky.com/local-ai/basalt) use the existing packs. Keep the v0.11.0 benchmarks separate. Long prompts, throughput and a second client were not tested in this upgrade.

## Model library · 29 December 2026

- Bootstrap installs the read-only dashboard. The [host checker](host.md#setup-and-verification) verifies it.
- [Operating guide and rollback](https://labonsky.com/local-ai/model-library) · [Dashboard #5](https://github.com/labonsky/models-cloud-lab/pull/5) · [Bootstrap #26](https://github.com/labonsky/bootstrap-cloud-lab/pull/26) · [Host checker #7](https://github.com/labonsky/check-cloud-lab/pull/7)
- The library defaults to **Group by family** and **Largest first**. Each block sums all matching variant sizes. Choose **Individual models** to compare models across families. Gemma includes TranslateGemma. Unrecognized model labels stay separate. Browser storage remembers the search, filters and sort order.
- Chromium replayed the HTTPS responses at five widths. All nine family blocks, variant-level filtering, totals, load status, file expansion, sorting, reload and recovery passed. The Gemma block contained six models and seven variants totaling 84.47 GiB.
- `models-cloud-lab.service` is enabled. Tailscale Serve proxies persistent HTTPS 28443 to the loopback HTTP service on the same port. The model directory is mounted read-only and the API key is outside the mount. No Funnel or policy changes.
- The lab host verified trusted HTTPS and matched 38 primary weight files across 29 model cards and 36 variants. Mistral MXFP4 → idle → DeepSeek STQ 3.250 → idle displayed correctly. Native DeepSeek MXFP4 stayed on the same card and remained unmarked.
- The effective policy allows FW13 on TCP 28443. The VPS is restricted to SSH. No browser check from FW13 was performed. Both GPUs returned to idle and the guests stayed parked.
- The 13 dashboard tests and the pinned bootstrap installer passed. The host checker passed all 113 checks after accepting btop’s lowercase booleans. Boot enablement was verified without a reboot. For future releases update the installer pin, installer digest, bootstrap README checksum and checker baseline together.

## Model download checks

- **Before downloading**, query `http://127.0.0.1:28443/api/models` on the lab host. Match the model, format, quantization and filenames to avoid duplicates. An unloaded model can already be on disk.
- **After downloading**, query the inventory again and verify the dashboard shows the expected variant, size and all shard paths. If it is missing, check the [download guide](https://labonsky.com/local-ai/model-library#check-model-downloads) before retrying. Verify checksums separately.
