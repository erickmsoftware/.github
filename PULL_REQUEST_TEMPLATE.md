## Summary

- What changed and why (keep diffs minimal and focused on one logical change).

## Hardware / Environment

- **GPU / SM:** (e.g., `NVIDIA GB10` / `SM121`, `RTX PRO 6000` / `SM120`, or CPU-only)
- **Software:** (OS, CUDA toolkit, PyTorch / vLLM version)
- **Interconnect (if multi-node):** (e.g., switchless 200G ConnectX-7 RoCEv2, MTU, GID index)

## Verification & Receipts

- Exact test / benchmark commands run and outputs:
  - [ ] Unit tests pass (`pytest -v` or documented repo command)
  - [ ] Lint & format pass (`ruff check . && ruff format --check .`)
  - [ ] Determinism / numerical parity checked (`0-ULP` or documented tolerances)
  - [ ] Unconfounded A/B control attached for any performance claim (no cherry-picked arms)

## Hygiene Checklist

- [ ] No secrets, API keys, personal emails, internal hostnames, or LAN IP addresses
- [ ] Raw JSON receipts or reproducible scripts included for any benchmark numbers
