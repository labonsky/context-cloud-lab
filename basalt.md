# Basalt context

[Shared LAB context](README.md) · [MCP access](mcp.md) · [Launcher](https://github.com/labonsky/basalt-cloud-lab) · [Dashboard](https://github.com/labonsky/models-cloud-lab)

## Local inference

Use the regular account on LAB through MCP. [Local AI](https://labonsky.com/local-ai) holds the operating instructions and measurements. The launcher runs independently of host bootstrap.

- Inspect `basalt-cloud-lab.service`, `basalt-cloud-lab-serve.service` and the [inventory](#model-download-checks) first. Record the loaded model and operating mode. Restore the starting state after tests.
- Confirm the [cloud is parked](openstack.md#verify-the-outcome) before starting inference. Run one model at a time. Stop Basalt before starting cloud guests. Avoid interrupting active requests.
- Use `python3 basalt.py` from `~/projects/basalt-cloud-lab` with `start deepseek`, `start mistral` or `stop`. Stop before switching. Use a [detached job](mcp.md#long-operations-and-recovery) for installs, downloads and model loading.
- After startup, check authenticated health and a short chat on loopback and the host’s own tailnet address on port `18080`. Check the dashboard’s exact variant. A same-host check leaves access from another device unverified.
- On shutdown, verify both transient units and their temporary Serve mapping are gone. Leave the dashboard and unrelated Serve rules alone. Keep the key and model files private.

## Model selection

- **DeepSeek V4.1 Flash** — Keep STQ 3.250 in split mode with direct Engram reads. It avoided NVMe expert spill in both benchmark suites. For native MXFP4 prefer split for throughput. Verify placement after startup. Peer mode reduced spill but slowed generation and left experts on NVMe despite the planner’s prediction.
- **Mistral 5 Nano** — Use MXFP4 in tensor mode, INT8 KV, speculation 4 and one text slot. Both launcher profiles use two GPUs and a 1,048,576-token context.
- [DeepSeek](https://labonsky.com/local-ai/benchmarks/deepseek) and [Mistral](https://labonsky.com/local-ai/benchmarks/mistral) benchmarks used v0.11.0. They did not compare answer quality.

## Engine upgrades

- A repeated start checks the versioned service description and working directory as well as profile, mode, context, health and Serve. An unversioned or mismatched unit stays running. Finish requests before stopping it.
- Check the [launcher pin](https://github.com/labonsky/basalt-cloud-lab/blob/main/basalt.py), installed binary and release compatibility independently. Update `VERSION` and `ARCHIVE_SHA256` together. The launcher checks new Linux x64 archives before extraction and new model packs separately. Existing engine directories are reused without a fresh integrity check.
- Follow the [operating guide](https://labonsky.com/local-ai/inference-engines/basalt) for upgrades and rollback. Preserve existing packs, the API key and the prior versioned engine. Check `basalt doctor` and each affected profile. For rollback, stop the engine and use the matching previous launcher and installation.
- [Launcher #11](https://github.com/labonsky/basalt-cloud-lab/pull/11) passed 11 isolated checks on 29 December 2026. All 319 packaged files matched the verified v0.12.0 archive. Mistral tensor and DeepSeek STQ split each passed authenticated health and chat on loopback and the host’s own tailnet address. The dashboard identified both variants. Repeat and conflicting starts preserved the process. Both units and the temporary mapping were gone after shutdown.
- [Launcher #9](https://github.com/labonsky/basalt-cloud-lab/pull/9) pinned v0.12.0 on 29 December 2026. A [Claude Code](claude-code.md) run at `--effort high` installed it alongside v0.11.0. Independent checks matched the archive digest and 319 packaged files. Both GPUs passed doctor. Both profiles passed health, chat, dashboard detection and shutdown. Long prompts, throughput and a second client were outside the upgrade test.

## Model library

- [Operating guide and rollback](https://labonsky.com/local-ai/model-library) · [Dashboard #5](https://github.com/labonsky/models-cloud-lab/pull/5) · [Bootstrap #26](https://github.com/labonsky/bootstrap-cloud-lab/pull/26) · [Host checker #7](https://github.com/labonsky/check-cloud-lab/pull/7)
- `models-cloud-lab.service` stays online when inference stops. Tailscale Serve proxies tailnet HTTPS on `28443` to loopback HTTP on that port. Use the private DNS name from `sudo -n tailscale serve status`. Keep the model mount read-only, the key outside it and Funnel off. The workstation has access to `28443`. The VPS has SSH access only, so run dashboard checks on LAB.
- The [host checker](host.md#setup-and-verification) verifies the dashboard. For a dashboard release, update [bootstrap and checker dependencies](host.md#installer-dependencies). Test the family and individual views, filters, sorting, reload and live model detection.
- The default groups by family and sorts by total matching variant size, largest first. TranslateGemma belongs to Gemma. Unknown labels stay separate. Browser storage retains preferences. [Prior dashboard checks](https://github.com/labonsky/context-cloud-lab/blob/785c199298fac88e6a8f50800f36e68acc9f09b85db064448589f12e898f2abf/basalt.md) cover five viewport widths, access limits and model switching.

## Model download checks

- **Before downloading**, query `http://127.0.0.1:28443/api/models` on the lab host. Match the model, format, quantization and filenames to avoid duplicates. An unloaded model can already be on disk.
- **After downloading**, query the inventory again and verify the dashboard shows the expected variant, size and all shard paths. If it is missing, check the [download guide](https://labonsky.com/local-ai/model-library#check-model-downloads) before retrying. Verify checksums separately.
- On 29 December 2026, the live API returned 36 variants, none loaded and no warning. Treat the count as a dated observation. Recheck the live inventory each time.
