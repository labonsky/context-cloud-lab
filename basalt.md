# Basalt handover

[Local AI on Wiki.js](https://labonsky.com/local-ai) is the source of truth for both models. Keep operational instructions and measurements there. The [launcher repository](https://github.com/labonsky/basalt-cloud-lab) contains the implementation.

- [Operating guide](https://labonsky.com/local-ai/basalt) covers installation, switching, Tailscale access, troubleshooting and verification history.
- [DeepSeek benchmarks](https://labonsky.com/local-ai/deepseek) and [Mistral benchmarks](https://labonsky.com/local-ai/mistral) preserve the test conditions and limitations.

- **Keep DeepSeek STQ 3.250 in split mode.** It led both benchmark suites with no expert spill to NVMe. The tests did not compare answer quality.
- If native MXFP4 is required, prefer split for throughput. Peer mode reduced spill but slowed generation. Verify placement after startup. The planner predicted zero spill, yet both peer starts left experts on NVMe.
- **28 December 2026** — STQ split was restored with 1M context and direct Engram reads. Authenticated health and inference checks passed locally and via the Tailscale address from the lab host.
- Check live status before switching models or starting cloud guests. Run one model at a time.

The Mistral benchmark runs predate the dual-model launcher. A live Mistral launch and remote chat through that launcher remain unverified.
