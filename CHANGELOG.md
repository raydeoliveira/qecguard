# Changelog

## 0.1.0
- Initial M1 clean-room scaffold, domain/port contracts, hardware QEC presets (`willow-105`, `sycamore-54`, `ibm-heron-133`), Stim `.dem` v1.15 parser/expander, and Free tools (`qec_lint_dem`, `qec_inspect_dem`, `qec_synth_dem`, `qec_sample_syndromes`).
- M2 metered QEC engines: Union-Find and lightweight MWPM-approx syndrome decoders (`qec_decode_benchmark`), multi-distance Lambda and threshold crossing sweep (`qec_threshold_sweep`), and QPU calibration drift safety shield (`qec_drift_shield`).
- M3 multi-surface delivery: dual human + `--json`/`--describe`/`--dry-run` CLI, stdio MCP, Streamable HTTP (`2025-03-26`) Cloudflare Worker with HTTP `402` x402 v2 / Polar / Bearer gate, Apify Actor & Standby MCP container, `server.json`, `glama.json`, and docs-truth verification suite.
