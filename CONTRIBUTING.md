# Contributing

Thank you for contributing to `erickmsoftware` open-source repositories.

## Engineering Standards

1. **Unconfounded A/B controls:** Compare one change at a time against a clean baseline on identical hardware, runtime, and config flags.
2. **Exact receipts over estimates:** Include committed JSON outputs or exact test commands and outcomes with every performance or correctness claim.
3. **Determinism checks:** When modifying reduction, quantization, or collective kernels, verify repeat `0-ULP` determinism (or document exact numerical tolerances and why).
4. **Hygiene & privacy:** Never commit secrets, personal email addresses, internal hostnames, or LAN IP addresses. Use generic hardware labels (e.g., `3-node GB10 triangle`).

## Local Checks

- Run `pytest -v` (or the repo's documented test command) and `ruff check .` before opening a PR.
- Keep diffs minimal and focused on one logical change.
- For hardware/multi-node changes, note GPU/SM, CUDA version, PyTorch/vLLM version, and interconnect settings (MTU, GID index, HCA count).

## Questions & Proposals

Open a thread in [GitHub Discussions](https://github.com/erickmsoftware/erickmsoftware/discussions) before starting large refactors or new kernel paths.
