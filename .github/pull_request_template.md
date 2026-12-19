## Summary & Root Cause

Describe the problem being solved, the underlying root cause, and what this PR changes.

## Invariants & Bring-Up Safety Impact

List which subsystems and invariants this change touches (for example: Darwin 25/27 `os_data` / `sucatalog` classification, OpenCore EFI builder or `Kernel->Patch` entries, `dyld_shared_cache` 16 KB CS slot tooling, `gg_bronze_metal_bridge.m` TBDR/UMA Metal coherency, or `gg_boot_patch.sh` `tmpfs` union overlay gating) and explain how those invariants remain intact.

## Verification

Check every command you ran locally and summarize the real output:

- [ ] `python3 -m unittest discover -s tests -v`
- [ ] `python3 .github/scripts/check_agent_policy.py --root .`
- [ ] `python3 OpenCore-Patcher-GUI.command --validate` (macOS)
- [ ] `sh -n tools/goldengate/gg_boot_patch.sh` (if shell scripts were touched)
- [ ] `make -C tools/goldengate/compat_shims` (macOS, if native shims were touched)

**Not verified locally:** (Explicitly state what could not be verified, such as macOS `--validate`, KVM boot tests, or bare-metal hardware testing.)

## AI Assistance Disclosure

State honestly whether an AI coding agent was used to draft, analyze, or modify any part of this PR. If yes, note which parts it assisted with and confirm that you reviewed and understand every changed line.

## Pre-Merge Checklist

- [ ] No binary offsets, signatures, or KVM/hardware test results were guessed or fabricated.
- [ ] `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, and `.github/CODEOWNERS` are intact.
- [ ] No proprietary Apple binaries, KDKs, shared caches, or firmware payloads are included.
- [ ] Unit tests under `tests/` were added or updated for behavioral changes.
