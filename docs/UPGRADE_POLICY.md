# Strata Upgrade Policy

**Rule: pin to the latest upstream release tag that is at least 7 days old
("main − 7", snapped to a tag), after a scoped review. Never pin a raw
date-based `main` commit.**

Adopted 2026-11-12. Rationale: upstream (Niko1221/Strata) ships a release every
1–2 days with no stable channel, so every pin is a judgment call — this turns
the judgment into a repeatable, auditable policy.

## Why 7 days

Upstream patches regressions within ~24 h (e.g. 0.2.13 → 0.2.13.1 in one day).
A release that has survived a week in the field has already absorbed its
day-1 breakers. Seven days is the aging floor, not a target — if the review
below fails, fall back one tag and re-run.

## Why snap to the tag, not a raw main commit

Tags are the commits upstream actually built, signed, and shipped. Each tag's
annotation names the exact source commit for every package — including the
**Qwen Linux-CUDA engine** we build from. A raw date-based main commit can sit
mid-merge or between engine builds: untested glue.

Pin the commit named in the tag annotation for the Qwen engine packages
(verified per release; e.g. v0.2.23 → `4560d03793482ef367294cfbd86a4df8d5679e72`,
the commit the annotated tag object `3cc9d598` points at).

## Scoped-review checklist (mandatory before every pin bump)

Reading 3,000 commits is not a review. Scope it to what this deployment uses:

1. **Read the tag annotations** between the current pin and the candidate —
   upstream writes detailed build notes per package.
2. **Risk-area-filtered log**:
   `git log --oneline <current-pin>..<candidate> | grep -iE "sm_70|sm_60|volta|expert.?profile|pack|cuda12|vision|mtp|openai|anthropic|resident|ple"`
3. **Flag re-grep**: confirm all serve flags used by
   `strata-iq3_s_abliterated.json` still exist in the candidate tree
   (`--ple-gguf --expert-profile --resident-experts --kv-grow --lookup-chain
   --prompt-cache-tail --conversation-cache-mib --pool-workers --adapt-async
   --vram-reserve-mib --spec-min-p --max-context --vision`), plus the
   `setup.sh` invocation flags.
4. **Build gate unchanged**: `STRATA_EXPERIMENTAL_SM60` still present in
   CMakeLists and still required for cc 7.0; CUDA 12.x still supported.
5. **Install-layout re-check** — does the candidate move where `setup` writes?
   0.2.16 moved the venv, `serve/`, `tools/`, the run configs, the logs,
   `models/ packs/ mtp/` and the compiled `engine-cuda12/` into `terminal/`
   inside the clone. Diff both trees for every path these scripts hard-code
   (`serve/server.py`, `.venv/bin/python`, `strata-*.json`, `data/`,
   `tools/iq_pack.py`): a flags-only review misses a layout move, and a layout
   move leaves a deployed unit pointing at a file that no longer exists.
6. Anything unresolved in Volta paths → **fall back one tag** and re-run.

Record the review result in the CHANGELOG entry for the bump.

## Deploy gate (bench before/after)

- Pre-flight: back up `expert-profile.bin` + the active config; record the
  current bench ladder (0.5.4 methodology: 3 configs × 6 tests) and the
  `/health` + `/v1/models` output.
- After deploy: re-run the ladder; decode/prefill deltas and expert hit rate
  go in `10_ACTIVE.md` / CHANGELOG. Vision re-check on Volta: `images: true`
  + `input_modalities: ["text","image"]` + one real image.
- A regression beyond noise is a rollback, not a debate.

## Rollback (always one command)

```sh
STRATA_COMMIT=<previous-pin> ./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes
```

Current rollback pin: `4560d03793482ef367294cfbd86a4df8d5679e72` (0.2.23, engine 0.1.70).
Previous: `0bdcef4682c5371f7bcf130c41791c7849d78205` (0.2.11, engine 0.1.57).

Since 0.5.8 the deploy forwards `STRATA_COMMIT` / `STRATA_VERSION` into the LXC
(`pct exec … -- env …`); before that the override died on the host, because
`pct exec` passes no environment through, and every "rollback" actually rebuilt
at the script's own default. `[7/7]` now prints what the checkout really is.

## Pin history

| Repo version | Strata pin | Engine | Tag date | Aged | Review |
|---|---|---|---|---|---|
| 0.6.0 | `e654c3151` (0.2.28) | Qwen 0.1.73 + q4-lite 0.1.74 | 2026-12-05 | 1 d ⚠ | PASS — CHANGELOG 0.6.0 |
| 0.5.8 | `4560d0379` (0.2.23) | 0.1.70 (in-repo) | 2026-11-27 | 4 d ⚠ | PASS — CHANGELOG 0.5.8 |
| 0.5.5 | `0bdcef468` (0.2.11) | 0.1.57 | 2026-11-05 | 7 d | PASS — CHANGELOG 0.5.5 |
| 0.4.2 | `7695859` (0.1.43) | 0.1.43 | 2026-10-11 | — | manual (pre-policy) |
| ≤0.4.1 | `fb58e0d` (0.1.41) | 0.1.41 | — | — | manual (pre-policy) |

⚠ 0.5.8 pins 0.2.23 at 4 days old, under the 7-day floor — a deliberate
exception taken for the cc 7.0 prefill/sizing work, not a policy change. The
policy-strict pick that week was `v0.2.21.1` (2026-11-24, 7 d). The deploy gate
still has to pass; if it does not, the rollback row above is the answer.

⚠ 0.6.0 pins 0.2.28 at 1 day old — the second deliberate exception. The
trigger: Qwen4-35B-A3B (released 2026-12-04) is supported day-0 only from
0.2.26 up, and the whole point of the rebuild is Qwen4 on this V100; the
policy-strict pick (≤0.2.21, 7 d old) cannot load the model at all. Risk is
mitigated by upstream's own Volta work in the tagged tree (q4lite has sm_70
tensor-core prefill + L32_VOLTA_PATH WMMA MoE; the q4 engine was measured on
3×V100 upstream, PR #7774) and by 0.2.28 bundling the 0.2.26/27 install-fix
rounds. **Deploy gate PASSED 2026-12-08** — rebuilt, IQ3_S served, then Qwen4-
35B-A3B UD-Q4_K_XL took over: 65 tok/s decode, ~1,560 tok/s prefill at 5.5k,
all 10,240 experts GPU-resident, 7.7 GiB VRAM free (CHANGELOG 0.6.0 § Live
validation). One-command rollback (0.2.23) stays ready.

## Versioning note

This repo keeps its **own version line** (0.5.x) independent of the engine pin:
the repo version tracks *our* changes (scripts, flags, model config, docs);
the upstream pin is data, recorded per release in the CHANGELOG title, the
README table, and the pin-history table above. Mirroring the upstream number
would break on any of: patching our scripts without an engine change, rolling
back the engine, or pinning an engine commit between app releases.
