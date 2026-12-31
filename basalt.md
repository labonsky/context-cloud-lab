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
- [DeepSeek](https://labonsky.com/local-ai/benchmarks/deepseek) and [Mistral](https://labonsky.com/local-ai/benchmarks/mistral) engine comparisons used v0.11.0. See the separate [v0.12.0 lens results](#optional-deepseek-lenses) for answer checks.

## Optional DeepSeek lenses

- [Launcher #12](https://github.com/labonsky/basalt-cloud-lab/pull/12) keeps stock as the default. Both adapters are already installed on LAB. Use `python3 basalt.py start deepseek --lenses` for one split-mode engine. Set `model` explicitly to `deepseek`, `deepseek-piecrust` or `deepseek-blaschke`. The same key grants access to all three. Stop and start ordinary DeepSeek to disable adapter selection.
- Follow the [operating guide](https://labonsky.com/local-ai/inference-engines/basalt#optional-deepseek-lenses) for recovery. `install-lenses` requires a stopped service and the existing STQ pack. It uses pinned inputs, converts the Piecrust edit, verifies both outputs and installs the pair with `models.json` in `~/.local/share/basalt-cloud-lab/lenses/`. Keep them outside `models/`. On an engine upgrade, check converter compatibility and router behavior again.
- Expect three IDs under `/v1/models` with both adapters parented to `deepseek`, and just one loaded STQ 3.250 variant on the dashboard. Authenticated chat with a missing or unknown model returned 404. Repeat starts and incompatible launch attempts preserved the running process.
- On 29 December 2026 Claude Code staged the adapters and ran the first comparison. A separate installation reproduced both adapter files byte for byte. Seventeen isolated checks passed. The merged launcher passed authenticated loopback and same-host tailnet tests for all three IDs. A second device remains untested. After shutdown both GPUs were idle and both transient units and the temporary mapping were gone. All 6 park checks and 113 host checks passed.
- [Local lens results](https://labonsky.com/local-ai/benchmarks/deepseek#optional-lenses) cover two runs with all three IDs and a standalone stock control. Neither lens showed a consistent advantage across tasks. With reasoning off, Piecrust passed 8/10 checks twice, the stock alias passed 8/10 then 7/10, and Blaschke passed 7/10 twice. All three answered the three missed questions correctly with default reasoning on retest. Keep stock as the default.
- To repeat the comparison, run `python3 benchmark_lenses.py` in lens mode or add `--stock` on ordinary DeepSeek. Both commands leave the server running.

## Engine upgrades

- A repeated start checks the versioned service description and working directory as well as profile, mode, context, health and Serve. An unversioned or mismatched unit stays running. Finish requests before stopping it.
- Check the [launcher pin](https://github.com/labonsky/basalt-cloud-lab/blob/main/basalt.py), installed binary and release compatibility independently. Update `VERSION` and `ARCHIVE_SHA256` together. The launcher checks new Linux x64 archives before extraction and new model packs separately. Existing engine directories are reused without a fresh integrity check.
- Follow the [operating guide](https://labonsky.com/local-ai/inference-engines/basalt) for upgrades and rollback. Preserve existing packs, the API key and the prior versioned engine. Check `basalt doctor` and each affected profile. For rollback, stop the engine and use the matching previous launcher and installation.
- [Launcher #11](https://github.com/labonsky/basalt-cloud-lab/pull/11) passed 11 isolated checks on 29 December 2026. All 319 packaged files matched the verified v0.12.0 archive. Mistral tensor and DeepSeek STQ split each passed authenticated health and chat on loopback and the host’s own tailnet address. The dashboard identified both variants. Repeat and conflicting starts preserved the process. Both units and the temporary mapping were gone after shutdown.
- [Launcher #9](https://github.com/labonsky/basalt-cloud-lab/pull/9) pinned v0.12.0 on 29 December 2026. A [Claude Code](claude-code.md) run at `--effort high` installed it alongside v0.11.0. Independent checks matched the archive digest and 319 packaged files. Both GPUs passed doctor. Both profiles passed health, chat, dashboard detection and shutdown. Long prompts, throughput and a second client were outside the upgrade test.

## Model library

- [Operating guide and rollback](https://labonsky.com/local-ai/model-library) · [Dashboard #8](https://github.com/labonsky/models-cloud-lab/pull/8) · [Bootstrap #33](https://github.com/labonsky/bootstrap-cloud-lab/pull/33) · [Host checker #11](https://github.com/labonsky/check-cloud-lab/pull/11)
- The [model locations](https://labonsky.com/local-ai/model-library#model-locations) are LAB (working NVMe), Warm (WD Black XFS pool) and Cold (four 16 TB HDDs in one ZFS RAIDZ1 pool). Unraid has no traditional array. The Samsung Btrfs pool is separate. The `models` share uses only the `cold/models` dataset. Both NFSv4 exports retain their private LAN rules and original mount paths.
- The [one-time archive](https://labonsky.com/infrastructure/nas#model-archive) copies the LAB model directory to Warm first. The NAS verifies those files against the source SHA-256 manifest before copying from Warm to Cold. Each destination is staged out of sight and checked against the same manifest before publication. No ongoing synchronization or deletion propagation is configured. A dashboard location alone does not establish a successful checksum comparison.
- A variant appears once across locations with matching format, relative weight paths and individual sizes. The inventory includes NAS-only variants. Each model's `locations` map uses `true` for present, `false` for missing and `null` for unknown. Only LAB contributes loaded status. Requests trigger independent background checks of Warm and Cold at most once per minute. Failures and results over two minutes old give unknown status.
- All 24 dashboard tests passed on 30 December 2026.
- On 31 December 2026, the NAS verified all 151 Warm files against the LAB SHA-256 manifest, then copied and verified all 3,539,156,359,607 bytes on Cold. Both NFSv4.2 mounts matched the file inventory. Loopback and private HTTPS showed 66 variants on each tier.
- The HDDs have a 30-minute idle timeout. Dashboard scans can wake them. Actual standby and a post-migration reboot remain unverified.
- After an earlier NAS reboot, both exports were configured but RPC registration had failed and NFS had no worker threads. Starting storage during the migration restored service. If locations show as unknown after a reboot, check the NAS NFS listener, worker count, private export rules and both LAB mounts.
- `models-cloud-lab.service` stays online when inference stops. Tailscale Serve proxies tailnet HTTPS on `28443` to loopback HTTP on that port. Use the private DNS name from `sudo -n tailscale serve status`. Keep the model mount read-only, the key outside it and Funnel off. The workstation has access to `28443`. The VPS has SSH access only, so run dashboard checks on LAB.
- The [host checker](host.md#setup-and-verification) verifies the dashboard. For a dashboard release, update [bootstrap and checker dependencies](host.md#installer-dependencies). Test the family and individual views, filters, sorting, reload and live model detection.
- [Installer #6](https://github.com/labonsky/models-cloud-lab/pull/6) backs up application and unit files, validates the JSON inventory before enabling the service and attempts to restore the previous service and private Serve route on failure. On 29 December 2026, 146 isolated scenarios passed. Live files matched, and the API (36 variants) and intended route passed without a reinstall.
- The default groups by family and sorts by total matching variant size, largest first. TranslateGemma belongs to Gemma. Unknown labels stay separate. Browser storage retains preferences. [Prior dashboard checks](https://github.com/labonsky/context-cloud-lab/blob/785c199298fac88e6a8f50800f36e68acc9f09b85db064448589f12e898f2abf/basalt.md) cover five viewport widths, access limits and model switching.

## Model download checks

- **Before downloading**, query `http://127.0.0.1:28443/api/models` on the lab host. Match the model, format, quantization, filenames and locations to avoid duplicates. Check the LAB field separately from copies on the NAS. An unloaded model can already be on disk.
- **After downloading**, query the inventory again and verify the dashboard shows the expected variant, size, all shard paths and location. If it is missing, check the [download guide](https://labonsky.com/local-ai/model-library#check-model-downloads) before retrying. Verify checksums separately.
- On 29 December 2026, the live API returned 36 variants, none loaded and no warning. Treat the count as a dated observation. Recheck the live inventory each time.
