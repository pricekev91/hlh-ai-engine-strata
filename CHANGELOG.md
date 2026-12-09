# Changelog

All notable changes to this repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
This repo's version line is independent of the Strata engine pin (see
[docs/UPGRADE_POLICY.md](docs/UPGRADE_POLICY.md) § Versioning note); the pin is
recorded in each release entry.

## [0.6.0] - 2026-12-06

### Added — Qwen4-35B-A3B on the V100: weights on disk + pin 0.2.23 → **0.2.28**

The point of this bump is capability: **Strata 0.2.26 added Qwen4-35B-A3B
day-0** (model released 2026-12-04) with its own engine, `strata-q4-lite`;
0.2.28 (2026-12-05) bundles the two days of install-fix rounds on top. The
previous pin (0.2.23, 2026-11-27) predates the model and cannot load it.

- **Weights staged on prox01**: `unsloth/Qwen4-35B-A3B-GGUF` **UD-IQ3_XXS**
  pair — `…-00001-of-00002.gguf` 17,214,963,808 B + `…-00002-of-00002.gguf`
  11,520,258,240 B — plus `mmproj-BF16.gguf` (0.9 GB vision encoder) and
  `MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf` (2.0 GB draft layer), all under
  `/srv/ai/models/Qwen4-IQ3_XXS/` (HDD pool; ~30 GB, downloaded 2026-12-05,
  ~11 min). The trunk pair (~17 GB) fits fully resident in the 32 GB card —
  no low-RAM expert swap expected; the 11.5 GB shard 2 is the PLE n-gram
  table (host mmap, same mechanism as `--ple-io mmap` on Flash-Next).
  Not on the SSD (`rpool/strata-models` is 78/87 GB with the IQ3_S pair).
- **Scoped review 0.2.23 → 0.2.28** (`e654c31512de7dce66cd767c210ffb28d8e26fb9`,
  tag v0.2.28) **PASS** per `docs/UPGRADE_POLICY.md`, performed against a
  full checkout of the tag (not GitHub previews):
  1. Tag annotations 0.2.24-0.2.28 read (Hy4-Flash GGUF, Ling-3.2 engine +
     Qwen engines to **0.1.73**, Qwen4/q4-lite **0.1.74**, 0.2.27-28 fix
     rounds: drafting-off, UD GGUF + pictures, download service).
  2. Risk-area review: Qwen engine 0.1.70 → 0.1.73 also rides this bump —
     it serves the IQ3_S path, so the bench gate matters for both models.
  3. **Flag re-grep PASS**: every flag this CT's configs use still parses —
     `--expert-profile --ple-gguf --resident-experts --kv-grow
     --lookup-chain --prompt-cache-tail --conversation-cache-mib
     --pool-workers --adapt-async --vram-reserve-mib --spec-min-p
     --ple-io --max-context` in `engine/src/program/generate.cpp` /
     `plan/plan_main.cpp`.
  4. **Build gate PASS**: `STRATA_EXPERIMENTAL_SM60` present, the CMake
     `base < 75` gate unchanged, the "CUDA 13 dropped sm_60/sm_70" note
     unchanged; our env-var invocation (`STRATA_EXPERIMENTAL_SM60=1`) and
     setup.sh option surface (`--family/--model/--gguf-dir/--low-ram/…`)
     all still present in `terminal/setup.py`, which now also knows
     **`--family qwen4`** as a first-class family.
  5. **Layout PASS**: same 0.2.16 `terminal/` layout as the current pin
     (`terminal/setup.py`, `terminal/serve/server.py`,
     `terminal/tools/iq_pack.py`) — the helpers already resolve it.
  6. **Volta-specific Qwen4 paths confirmed in the tagged tree**:
     `q4_engine.cu` "CUDA sm_70+: tensor-core prefill is the default"
     (sm_80+ int8 prefill deliberately not forced on sm_70), `q4_moe.cu`
     `L32_VOLTA_PATH` WMMA group step, `qsa_prompt_attn_sm70_bench` +
     the "v100/gdn-chunk" Volta GDN recurrence on the Qwen engine side
     (opt-in `STRATA_GDN_CHUNK`). Upstream measured the q4 engine on
     **3×V100** (PR #7774) and ran the UD GGUFs on V100 boxes (PR #7790).
- **Aged 1 d — under the 7-day floor**: second deliberate exception (first
  was 0.5.8/0.2.23 at 4 d). No 7-day-old tag can load Qwen4; the exception +
  rationale are recorded in `docs/UPGRADE_POLICY.md` pin history. The
  0.2.23 pin becomes the documented rollback (it never deployed — see
  0.5.9/0.5.10 aborted attempts; it is a clean tree).

### Changed
- `configure-hlh-ai-engine-strata.sh`: `STRATA_VERSION` 0.2.23 → **0.2.28**,
  `STRATA_COMMIT` → `e654c31512de7dce66cd767c210ffb28d8e26fb9`, pin comment
  rewritten (what the bump buys on Volta + new rollback row).

### Live validation — 2026-12-08 (deployed + Qwen4 serving)

Deploy: nuke/rebuild on 2026-12-08 (backup
`/srv/ai/models/strata/pre-rebuild-20261208-122158`); the 0.2.28 tree built
on the Volta path and IQ3_S served, then Qwen4 was installed manually and
took over. The installed quant is **UD-Q4_K_XL** (pack
`qwen4-35b-a3b-ud-q4_k_xl`, prepared `trunk40.gguf` + 40x256 expert profile);
trunk + PLE shard moved to `/srv/ssd-models/qwen4-35b-a3b/`. The q4-lite
engine component is **0.1.77** (upstream feed, CUDA 12). Config:
262,144 ctx, int8 KV with 32k resident cells, vision on (CPU tower), effort
high; installed without drafting, then MTP turned on in the tuning pass below.

Measured on the V100 (this board: Gen3 x4 OCuLink, 24 cores, 55 GB):

| Test | Result |
|---|---|
| Decode, 500 tok, effort off | **94.5 tok/s** base → **155-160 tok/s with MTP** |
| Thinking answer, 129 tok | **70.0 tok/s** base → **124-135 tok/s with MTP** |
| Prefill, 5.5k prompt | **~1.2-1.5k tok/s client, 1.66-1.68k engine** (no MTP effect, ±12% restart noise) |
| Vision | works; `images: true`; 340-token image **0.36 s CPU** warm, "42" correct |
| Expert residency | **10,240/10,240 slots on GPU, 19.92 GiB; 6.8 GiB VRAM free with MTP** |
| PLE / KV | PLE 10.7 GiB locked in RAM (49 s); KV 32k/262k cells resident (2.58 GiB pinned) |
| MTP | 928 MiB VRAM, **drafts accepted 788/884 (89%)**, engine decode in log ~179 tok/s |

For comparison, the Qwen3.8-Flash-Next IQ3_S baseline on the same box was
41-54 tok/s decode and 367-779 tok/s warm prefill (110-120 cold at 60-79k);
it also ran with **vision on** (`--vision gpu` since 0.5.0), so its decode
sample carries the resident encoder's VRAM cost. Qwen4 at UD-Q4_K_XL beats it
on both, with every expert resident and zero swap; test shapes differ
(footnotes below). QFN was re-measured on the same harness on 2026-12-09
(§ QFN 3.8 vs Qwen4 A/B): 54 base / 120 MTP decode, 379-381 prefill.

#### Tuning pass — MTP and vision placement (2026-12-08)

Same prompts per arm, one restart between arms. `MTP` = the MTP head fetched
and packed on the box (`mtp_fetch.py` → `mtp_pack.py --experts q8_0` →
`mtp_rt.py`, `mtp-rt/dense.bin` + `experts.bin`), config `qwen4_mtp` +
`qwen4_mtp_mode: on` + `qwen4_mtp_spec: 3`; the install's `"mtp": false`
must be removed. `Vision GPU` = `vision.gpu: true` (server passes `--gpu` and
adds `--vram-elastic`; `strata-vision` loads its tower on the V100).

| Arm | decode 500 tok | thinking 129 tok | vision warm, 72 tok |
|---|---|---|---|
| **Qwen3.8-Flash-Next IQ3_S** (baseline, historical) | 41-54 † | — | on (GPU), not timed |
| Base | 94.5 | 70.0 | 0.31 s CPU |
| **MTP** | **138.6 / 152.5 / 161.4** | 78.7 / 110.3 / 133.5 | 0.24-0.27 s CPU |
| Vision GPU | 97.1 | 76.1 | 0.23 s GPU |
| MTP + Vision GPU | 154.9 / 160.2 | 123.8 / 135.3 | 0.24-0.33 s GPU |

† QFN decode: 41.8-47.5 tok/s typical, 54.4 at 75K ctx (0.5.4), 39.1-54.7
spread; measured on the 0.2.11-0.2.23 line (engine 0.1.57-0.1.70), not the
500-token effort-off test. It ran **vision-on** (`--vision gpu`, the IaC
default since 0.5.0), so the resident encoder's ~1.1-1.4 GB / ~850 expert slots
(~3-5% on 16 GB cards upstream) is in that sample; no image-latency samples
were kept. Prefill 367-779 is from 2026-10-11 (3,425 tok in 9.3 s = 368;
80,505 tok in 103 s = 782; 0.5.4 ladder 567-589) — predates 0.5.0 vision, but
text prefill is unaffected by the encoder. Not the 5,529-token test; IQ3_S's
expert cache was split VRAM/RAM (12.6-15.7k slots, ~90% hit), so this stays a
historical column.

Verdict: MTP is a clear **~1.5-1.6x decode** win at 89% acceptance and is
now on in the live config. GPU vision **did not help**: identical warm time
on a realistic 340-token image (0.37 s vs 0.36 s CPU), a 6.3 s lazy tower
load on first use and 907 MiB of VRAM; the CPU tower stays. Answers were
"42" in every arm on 5x7 pixel-font images at two sizes (the earlier "4" was
a 3x5/16 px test image, not a model error).

#### QFN 3.8 vs Qwen4 A/B — same harness (2026-12-09)

To compare against the prior model on the current install instead of the
historical engine line, QFN 3.8 IQ3_S was re-seeded to the SSD (it cannot run
at spec from the HDD: 1-2 tok/s), measured in two arms, then removed; the
Qwen4 SSD pair, unit and config were restored and **SHA-256 verified**
(`/srv/ai/models/strata/backup-20261209/`). Same harness inside the CT
(`/root/bench.py`, engine-log timings): 3x 520-token decode
(`reasoning_effort: none`), 129-token thinking, a fresh 5.5k prefill, and
224x224 / 1200x900 images cold+warm, one restart per arm.

| Arm | decode 520 tok | thinking 129 | prefill 5.5k | vision warm small/large | drafts |
|---|---|---|---|---|---|
| QFN 3.8 IQ3_S base (no MTP) | 53.9 / 54.4 | 29.2 | 379 | 0.49 / 0.53 s | 5.8% |
| QFN 3.8 IQ3_S MTP (`--spec 4`) | 118.5 / 120.5 | 30.4 | 381 | 0.42 / 0.41 s | 95.8% (decode 99.7%) |
| **Qwen4 UD-Q4_K_XL MTP (live)** | **183.5 / 184.3 / 185.5** | **147.3** | **1,595** | **0.14 / 0.15 s** | 90.0% |

Numbers are engine-internal; the Qwen4 row's client wall is 168 tok/s. The
first decode after a restart is cold and excluded (QFN MTP 53.1, base 31.9).
QFN's MTP gives 2.2x on repetitive decode (99.7% acceptance) but reasoning
text accepts ~70% and stays ~30 tok/s, so Qwen4's advantage is largest on
thinking (**4.8x**) and prefill (**4.2x**). QFN's vision budget spends ~3x
the prompt tokens on the large image (1,025 vs 338). Restore checked: unit
`1c9ce6…`, config `5be26e…`, SSD `419b93…`/`669b6a…`, `/health` qwen4,
10,240 experts, 25,848 MiB VRAM. Laptop reference (Q4 IQ2_S, RTX 2060 6 GB):
47.5 decode, 525 prefill, 0.44/0.40 s warm vision. **Gotcha:** a native IQ
pack must keep `--spec T` (T>=2) even with MTP off.

Remaining: 1M context, A/B vs the staged UD-IQ3_XXS, `q4_*` registry entries
in `strata-switch-model.sh`, abliterated branch restore-or-retire.

### Not done here (deliberate)
- No `--model q4_*` registry entry in the deploy/configure scripts yet: the
  deploy still builds the engine and serves the IQ3_S baseline. Qwen4 comes
  up as a manual install/switch step on the running 0.2.28 CT (upstream
  Terminal: `strata scan/install` from `/srv/ai/models/Qwen4-IQ3_XXS`,
  `--family qwen4`; pictures read via the UD mmproj; MTP is one drafting
  flag). Registry entries in `strata-switch-model.sh` follow once the manual
  path's real config shape is known from the live 0.2.28 setup.

## [0.5.11] - 2026-12-02

### Added — boot-time huge pages on prox01 (deploy `[0b/7]`) + arena/PLE speed fixes

Diagnosing cold-prefill (60k prompt: 120 tok/s, 500+ s TTFT) and long-context
decode (33 tok/s at 21k context) off the live engine log found three fixable
causes; two are config flags, one is host-level:

- **Expert arena on 2 MB huge pages.** The engine requests exactly 23983 x 2
  MiB pages with `MAP_HUGETLB`; the pool did not exist (`vm.nr_hugepages=0`,
  and a runtime sysctl on a busy 61 GB host gets `HugePages_Total: 0` -
  validated live). The deploy now stages `hugepages=24576 default_hugepagesz=2M
  hugepagesz=2M` into **`/etc/kernel/cmdline`** (this host is systemd-boot:
  `/etc/default/grub` is dead config) + `proxmox-boot-tool refresh`, warns
  that a prox01 reboot is pending, and skips with a warning under 60 GiB of
  host RAM. Confirmed live: after reboot the log flips from `MAP_HUGETLB
  unavailable` to `hugetlb 2 MB pages`, arena 46.85 GiB, 593 pages spare.
- **`--ple-io mmap`.** The PLE table (320,001,536 rows x 90 B = the whole 28.8
  GB shard 2) ran `direct`: unbuffered 4 KiB O_DIRECT reads at 570 rows/s =
  ~2 MB/s on rpool's DRAM-less AirDisk (its ZFS 128 KiB records make each row
  one big random read). mmap amortizes ~1,420 rows per block fault and upstream
  measured 40-100x on DRAM-less drives (#2040: the opposite on SATA - ours is
  NVMe). The page-cache room comes from the arena moving to huge pages.
- **`--pool-workers 13 -> 11`.** 12 physical cores: the engine pinned 11
  workers + host on cores 0-11 and the 2 extra workers shared cores unpinned;
  the engine itself recommends 11 ("Two workers on one core share its memory
  bandwidth and slow each other down").

Baseline before the changes (from `strata-iq3_s.log`): cold 60-79k prompts
110-120 tok/s, warm re-reads ~250 tok/s marginal, decode 22-46 tok/s. Measure
after the next rebuild: cold-prompt TTFT, decode tok/s, and the adaptive-tier
swap rounds after a long prefill.

## [0.5.10] - 2026-12-01

### Fixed — the bootstrap died seeding the expert profile: `data_dir: command not found`

The 0.2.16 layout helpers added in 0.5.8 (`app_dir`, `venv_python`, `serve_py`,
`engine_dirs`) left out `data_dir`, which the profile-seeding block calls twice.
Under `set -euo pipefail` the in-container bootstrap stopped in `[5/6]`, after
the vision check and **before** `/etc/systemd/system/strata.service` was
written:

```
/root/strata-bootstrap/configure-hlh-ai-engine-strata.sh: line 678: data_dir: command not found
mkdir: cannot create directory '': No such file or directory
```

LXC 115 was left running with Strata installed and the pack built, but no
service; the deploy stopped before `[7/7]`. `data_dir()` now returns
`<app_dir>/data` — `/opt/strata/terminal/data` from 0.2.16, the clone root
before that — matching the helpers beside it. No other helper was missing.

Recovery without a rebuild: `git pull`, push the fixed script into the running
container and re-run it with the deploy's arguments:

```bash
pct push 115 configure-hlh-ai-engine-strata.sh \
  /root/strata-bootstrap/configure-hlh-ai-engine-strata.sh --perms 0755
pct exec 115 -- bash /root/strata-bootstrap/configure-hlh-ai-engine-strata.sh \
  --bootstrap-inside --model IQ3_S --vision gpu
```

The script's defaults for `--allowed-hosts` are the same as the deploy's. A
normal deploy also works; it destroys and rebuilds 115 and reseeds the base
pair as of 0.5.9.

## [0.5.9] - 2026-12-01

### Changed — every deploy restores the BASE pair: the SSD is always purged and reseeded

The seed used to keep an SSD pair that matched the published `IQ3_S` names and
purge only when it did not. That made two deploys of the same commit able to run
different weights (whatever happened to be on the SSD), and the fine-tune this
CT actually runs — `Qwen3.8-Flash-Next-GSQ-RCO-abliterated-IQ3_S-…` — only
survived or vanished depending on which branch the check took. A deploy is now
a **consistent rebuild**:

- `rpool/strata-models` is **purged on every run** (any quant, any fine-tune)
  and the published base `IQ3_S` pair is copied from `/srv/ai/models`. No
  "pair already present" short-circuit, no variant matching.
- The purge still refuses to run unless **both** HDD source shards exist, so it
  can never strand the box without a model; the error now names the pairs it
  found on the HDD and points at the switcher for the fine-tune
  (`strata-switch-model.sh --to iq3_s_abliterated`).
- Each copied shard is **size-checked** against its source before the bootstrap
  runs, so a short rsync cannot look like a seeded pair.
- A pre-purge projection (`available + used`) refuses before deleting anything
  when even a full purge cannot hold the pair + 8 GiB.

### Fixed — the space gate read a stale `zfs available` and aborted after purging

The first 0.2.23 deploy (v0.5.8) reached `[4/7]`, purged the SSD, and then
refused to copy:

```
ERROR: not enough space on rpool/strata-models to seed IQ3_S (need 78G + 8G headroom, avail 8.6G even after purging).
```

The purge had freed the space. ZFS reports freed blocks only once the
transaction group commits; the gate read `zfs get -Hp -o value available`
**once**, immediately after `rm -rf`. Seconds later the dataset was empty and
`available` was 86.7 GiB — the same run would have passed. LXC 115 had already
been destroyed at `[2/7]`, so the board was left with no service; the model pair
was intact on the HDD.

- The gate now **waits up to 60 s** for `available` to reach need + 8 GiB,
  printing the figure once. This is the fix the model switcher got in 0.5.7
  (`5a8934d`) and the deploy never picked up.
- The timeout message states that the purge is done and that the seed is
  idempotent, so the recovery is a plain re-run.

## [0.5.8] - 2026-12-01

### Changed — engine pin 0.2.11 → **0.2.23** (in-repo engine 0.1.70), second bump under the upgrade policy

- **`STRATA_COMMIT` pinned to `4560d03793482ef367294cfbd86a4df8d5679e72`**
  (`v0.2.23`, annotated tag object `3cc9d598`, tagged **2026-11-27** — the newest
  upstream release at the time of this bump). `STRATA_VERSION` default is now
  `0.2.23`; the engine this builds from source is **0.1.70**
  (`engine/CMakeLists.txt:13 project(strata VERSION 0.1.70)`), up from 0.1.57.
- **Aged only 4 d at the bump, below the policy's 7-day floor** (0.2.23 reaches
  7 d on 2026-12-04). The policy-strict pick was `v0.2.21.1` (2026-11-24, exactly
  7 d); 0.2.23 was taken deliberately for the cc 7.0 prefill work, and the deploy
  gate (bench ladder + `/health` + one real image) is what decides. **Rollback is
  one command** and lands on the previous pin, `0bdcef468` (0.2.11, engine 0.1.57).
- **Scoped review 0.2.11 → 0.2.23: PASS** (checklist `docs/UPGRADE_POLICY.md`,
  3,234 commits between the pins; 542 hit the risk-area filter, 64 are
  Volta/Pascal/CUDA-12-specific). Verified against the extracted trees of both
  pins, not against the release notes:
  - **Serve flags re-grep — PASS.** Every flag this deployment writes into
    `strata-iq3_s.json` is still in the candidate tree: `--prefill --kv-grow
    --adapt-async --expert-profile --expert-profile-save
    --expert-profile-save-every --pool-workers --lookup-chain --prompt-cache-tail
    --conversation-cache-mib --ple-gguf --resident-experts --vram-reserve-mib
    --spec-min-p --max-context --vision`.
  - **`setup.sh` options — PASS.** All 15 the bootstrap passes are still
    accepted (`--setup --family --model --context --kv --vision --gpu --port
    --host --data-dir --low-ram --no-start --yes --gguf-dir --vision-tokens`);
    root `setup.sh` is now a launcher that execs `terminal/setup.py "$@"`.
  - **Build gate unchanged — PASS.** `STRATA_EXPERIMENTAL_SM60` is still the
    Volta/Pascal door and is still required for cc 7.0: `engine/CMakeLists.txt:795`
    and `terminal/setup.py:2106-2145` (`sm_70_admitted()` returns on
    `STRATA_EXPERIMENTAL_SM60=1`, same wording as 0.2.11). CUDA 12.x source build
    unchanged, so CUDA 12.8 + userspace 580.65.06 stay.
  - **Model identity — PASS.** `--model IQ3_S` under `--family qwen` still
    resolves to `ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF` and the same two
    published shard names (`Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-0000{1,2}-of-00002.gguf`,
    `terminal/setup.py:413-436`), and `gguf_dir_shards` still consumes a local
    split pair, so the `--gguf-dir /srv/ssd-models` no-download path is intact.
  - **Drafting — no change for this family.** DFlash 2 replaces DSpark for the
    *Inkling* family only (the `dflash2` file key exists just there,
    `terminal/setup.py:901`); `auto_drafter()` (0.2.16 P14) answers `None` when
    the MTP layer is already on disk, so the Qwen pack keeps the ~5 GB MTP draft
    layer and `--lookup-chain 2` behaves as before.
  - **Volta-relevant content in the range (why the 4-day-old tag is worth it):**
    a bare `--prefill auto` takes the 32768 chunk ceiling on cc 7.0 single cards,
    model sizing now says "fits / may run slower" instead of "too big" for a
    V100 32 GB with 31 GB RAM, `moe_iq4_w4a8` device code compiles for sm_60..75
    again, `qsa_select` dropped `__match_any_sync` below sm_70, and the
    `tools/vision --tower auto` rules were reworked for the low-cc classes.
- **LXC 115 is NOT rebuilt by this change** — the IaC moves to 0.2.23, the live CT
  still serves 0.2.11 (`0bdcef46`) until the deploy below is run.

### Fixed (upstream 0.2.16 layout move — without this the 0.2.23 deploy starts nothing)

At 0.2.16 upstream moved the Terminal, **and everything `setup` writes**, into
`terminal/` inside the clone: `setup.sh` execs `terminal/setup.py`, and
`setup.py::move_over_old_layout()` renames a pre-0.2.16 clone's state into
`terminal/` on its first run — `strata-*.json` run configs, `strata-*.log`,
`models/ packs/ mtp/`, the compiled `engine-cuda12/` — while `setup.sh` moves
`.venv` before Python even starts. `engine/` at the clone root is now the
engine's **source**. Both trees were diffed pin-to-pin to confirm this:
`serve/server.py`, `setup.py` and `tools/iq_pack.py` exist at the root at
`0bdcef46` and only under `terminal/` at `4560d037`.

Every path in the scripts that had the old layout baked in now resolves both:

- `configure-…sh`: new `app_dir() / venv_python() / serve_py() / engine_dirs() /
  data_dir()` helpers, resolved **at the point of use** (right after a checkout
  the old root `.venv` is still there and the configs have not moved yet). They
  feed the tuning-flag patch, the vision helper search, the `data/` profile
  restore, `WorkingDirectory=`, the `ExecStart=` python + `serve/server.py`, and
  the config-JSON lookup (app dir first, clone root second).
- `strata-switch-model.sh` **v1.2.0**: detects the layout once in the CT
  (`ct test -f /opt/strata/terminal/setup.py`, read-only so `--dry-run` is safe),
  then uses it for the pack builds (`cd $APP_DIR && .venv/bin/python
  tools/iq_pack.py`), for where the new `strata-<tag>.json` is written and
  pointed at from the unit, and for the engine-log hint.
- `deploy-…sh`: the pre-rebuild snapshot takes `data/` and the run configs from
  whichever directory this CT actually has, always landing them as
  `pre-rebuild-*/data/` + `pre-rebuild-*/strata-*.json` so the bootstrap's
  restore step reads one shape either way; the warning/summary paths now name
  `/opt/strata/terminal/…`.

### Fixed (rollback path was a no-op — `STRATA_COMMIT` never reached the container)

`docs/UPGRADE_POLICY.md` and `10_ACTIVE.md` both advertise
`STRATA_COMMIT=<previous-pin> ./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes`,
but `pct exec` passes no environment into the CT: the override died on the host
and the container rebuilt at the script's own default. The deploy now forwards
`STRATA_COMMIT` / `STRATA_VERSION` by name (`pct exec … -- env …`) and prints
what it forwarded, and `[7/7]` reports what the checkout **actually** is
(`git -C /opt/strata describe --tags`) instead of trusting the pin text.

### Docs

`README.md` engine row + `[6/7]` step + pinned-externals list, and
`docs/UPGRADE_POLICY.md` (rollback pin, pin history, the 4-day deviation and the
env-forwarding fix) follow the new pin.

## [0.5.7] - 2026-11-12

### Added (switcher v1.1.0) — numbered interactive menu

- `show_models` now prints a `#` column; interactive mode accepts the menu
  number **or** the tag name (menu order = sort order; invalid numbers die
  with the valid range). v1.0.x only took tag names.

## [0.5.6] - 2026-11-12

### Added — the model switcher enters the repo (was an untracked script on prox01)

- **`strata-switch-model.sh` v1.0.1** — model switching for Strata is not
  `ln -s`: it needs pack completeness, PLE-table handling, HDD→SSD seeding,
  per-tag expert profiles and a health-gated config swap. The switcher does
  all of it: derives the new config from the LIVE one (every tuning flag
  carried over), reuses the byte-identical PLE shard-2 via hardlink (quant-
  independent — saves 26.8 GiB and ~5 min), auto-builds missing packs
  (`--build-pack`), verifies shard sizes against published values
  (`--check-hf`/`--strict`), dry-runs with a full config diff, and
  auto-rolls-back (unit + re-seed of the old shards) when the new model
  fails `/health`. It lived untracked in prox01's checkout until now.
- `deploy-…sh` installs the switcher to `${MODEL_HOST_DIR}/` on every deploy
  (repo is the source of truth for both locations) and resets
  `strata/active.json` to what the deploy actually seeded, so `--rollback`
  can never point at a model the rebuild deleted.
- README: "Switching models" section.

### Fixed (switcher, from the pre-commit review)

- Unreachable pre-delete space check (`… && [ ! -d "$SSD_HOST_DIR" ]` could
  never fire); the enforceable gate is the post-delete one, now commented.
- Duplicate `gib()` definition removed.
- `-h` printed a fixed line slice (2-45); now extracts the header comment
  block dynamically.
- `EXP`/`HF` tables documented as verification data for known quants —
  discovery is dynamic, unknown tags stay switchable.

### Changed — the seed step now purges and reseeds (the 0.2.11 deploy deadlocked here)

- **Rebuild with a non-matching pair on the SSD failed the capacity gate**: the
  seed looked for the published `${MODEL_QUANT}` pair, found foreign shards
  (e.g. an abliterated fine-tune pair), matched no pattern, deleted nothing,
  and refused to copy 78 GB onto a pool already holding 78 GB. That is exactly
  what stopped the 2026-11-12 cutover at step [4/7].
- New behavior: when the wanted pair is absent, **verify both HDD source
  shards exist first** (refuse to purge otherwise), then delete everything in
  `${MODEL_SSD_HOST_DIR}` (the dataset is disposable; the HDD pool is the
  source of truth), re-check capacity after the purge, copy the pair, and
  carry the `.done` markers. When the pair is present it is kept (idempotent).
- Same run, live: `rpool/strata-models` carried an `abliterated` pair while the
  IaC seeded the published name — the purge made the reseed complete (engine
  0.1.57 serving `qwen3.8-flash-next-iq3_s` since 2026-11-12 ~09:46).

## [0.5.5] - 2026-11-12

### Changed — engine pin 0.1.43 → 0.2.11 (engine 0.1.57), first bump under the upgrade policy

- **`STRATA_COMMIT` pinned to `0bdcef4682c5371f7bcf130c41791c7849d78205`
  (v0.2.11, engine 0.1.57, tagged 2026-11-05 — the source the Qwen
  Linux-CUDA engine packages were built from).** Lag at bump: ~3,045 commits
  / 32 days behind upstream `main`.
- **New: [docs/UPGRADE_POLICY.md](docs/UPGRADE_POLICY.md)** — candidate =
  latest upstream tag ≥ 7 days old ("main − 7", snapped to a tag, never a raw
  main commit) + scoped-review checklist + bench gate + one-command rollback.
- **Scoped review `7695859..0bdcef468`: PASS.** All 13 serve flags intact;
  `STRATA_EXPERIMENTAL_SM60` gate unchanged (still required for cc 7.0);
  CUDA 12.x still supported. Lands with this bump: the community Volta/Pascal
  perf-PR group (35 commits, engine 0.1.46), the V100 card-admission fix, and
  cuda12 packages that now ship sm_60/61/70 (#3503). No breaking changes on
  our path (window is app/Metal/DeepSeek/catalog churn + two serve fixes).
- **Rollback:** `STRATA_COMMIT=7695859aa13afb248bdb4d36f9b2e95707db079d
  ./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes`.
- **Pending:** nuke/rebuild of LXC 115 with the new pin (`10_ACTIVE.md`).
  Pre-flight: back up `expert-profile.bin` + active config; record the 0.5.4
  bench ladder and `/health` + `/v1/models` output first.

## [0.5.4] - 2026-10-22

### Changed — new baseline: 24-core CT + 256K context

- `LXC_CORES` 12 -> **24** (`pct set 115 -cores 24`, applied live, no CT
  restart). The 12-core allocation exposed only 9 physical cores (cpuset
  `2-4,6,8,14,16,18-19,21-23`); the engine pins one CPU-expert-pool worker per
  physical core, so 3 physical cores were dead weight.
- `STRATA_CONTEXT` 131072 -> **262144** (`--max-context`). Validated live: a
  75,531-token prompt loaded and decoded at 54.4 tok/s (prefill 663 tok/s);
  RAM settled 39/56 GB, VRAM unchanged — `k8v4` + `--kv-grow` allocate KV on
  demand, and decode stays near-flat as context grows (sparse attention).
- `--pool-workers` 10 -> **13** (12 physical cores + host thread, matching the
  engine's one-worker-per-core pinning; 10 was right for the old 9 usable).
- Benchmark (2026-10-22/23, 3 configs x 6-test ladder x2, prompts to ~120K):
  decode steady-state (38K/75K/120K ctx) 51.7 -> 53.9 (24c) -> 53.1 tok/s
  (256K) = +3%, noise. Prefill 589 -> 567 -> 572 tok/s = -3%, noise. The
  2x context costs nothing measurable at runtime (TTFT @120K ~212 s in all
  configs); the extra cores neither help nor hurt (decode is GPU-bound,
  prefill is expert-streaming-bound). An earlier round suggested cores
  doubled prefill - cold-page-cache artifact, corrected here. Full report:
  `ai-tmp/strata-bench-2026-10-22.md` on the workstation.
- Live state already on the new baseline (CT 115 cores, `/opt/strata/strata-iq3_s.json`).
  Pre-change backups on the CT: `strata-iq3_s.json.bak-p1` (12c/128K/pool10),
  `.bak-p2` (24c/128K/pool13). Engine restart cost after the change: ~12 min
  (55 GB experts through a 56 GB CT) — avoid unnecessary restarts.

## [0.5.3] - 2026-10-16

### Fixed (`ssh root@192.168.1.15` still refused after a rebuild)

Two independent bugs stacked up, so a rebuilt CT had **no working SSH path at
all** even though 0.5.1 claimed to have fixed it:

1. **The 0.5.1 drop-in deleted itself.** The bootstrap gated the drop-in on a
   bare `sshd -t` and removed the file when the test failed. `ssh.service` has
   `RuntimeDirectory=sshd`, so while the service is stopped `/run/sshd` does not
   exist and `sshd -t` fails on something that has nothing to do with the
   drop-in — and dpkg stops `ssh.service` **and** `ssh.socket` mid-way through
   the `[1/6]` apt install. Live evidence from the 03:00 rebuild: journal shows
   `Stopping ssh.service` / `Closed ssh.socket` at 03:01:38, the
   `sshd_config.d` directory mtime is 03:14:26 (write + delete in the same
   second) and it was empty afterwards, `sshd -T` →
   `permitrootlogin without-password`. The WARNING scrolled past in the
   bootstrap output.
2. **Nothing ever set a root password.** Ubuntu's LXC template ships root with
   no password, so even a correct `PermitRootLogin yes` answers
   `Permission denied`. The sibling repos already do this during deploy
   (`lab-opskit/create-lxc.sh` `[4/6] Setting root password`,
   `hlh-ai-engine-vllm` `LXC_PASSWORD`); Strata's deploy did not.

### Added

- `--root-password PASS` / `LXC_PASSWORD=…` on the deploy script, plus an
  interactive prompt (hidden, confirmed twice) when stdin is a TTY, plus a
  generated hex password printed **once** in the summary for `--yes`/cron runs.
  Applied with `chpasswd` fed from a `pct push`ed temp file (mode 600, shredded
  on the host, removed in the CT) — never in argv, where `ps` would show it.
  Nothing is stored in the repo or in the LXC config.
- Root SSH is now applied **host-side right after `pct start`, before the
  bootstrap** (`apply_root_ssh`), so it also works with `--no-bootstrap` and
  survives a bootstrap that dies during the compile/mmproj download/pack.
  Followed by a real probe from prox01: TCP/22 open + an
  `ssh -o PreferredAuthentications=password` handshake that must answer
  `password` (a key-only server answers `publickey` only). The probe logs one
  deliberate failed attempt in the CT journal.
- `systemctl enable ssh` — dpkg leaves ssh **stopped** after configuring
  `openssh-server`, which is why the rebuilt box was not even listening on 22
  until someone started it by hand.

### Changed

- Drop-in renamed `60-root-password.conf` → **`99-root-login.conf`**, the name
  `lab-opskit/create-lxc.sh` and `hlh-ai-engine-vllm` already use, with the same
  four lines (`PermitRootLogin yes`, `PasswordAuthentication yes`,
  `KbdInteractiveAuthentication no`, `UsePAM yes`). Both scripts delete the old
  `60-` file, so a re-run migrates.
- The bootstrap's `sshd -t` gate now creates `/run/sshd` first, and on failure
  re-tests **without** the drop-in: if the config fails either way the failure
  is pre-existing and the drop-in is kept (with a warning); it is only removed
  when it is actually the cause. No more silent revert to Ubuntu defaults.
  Both scripts also `systemctl reset-failed ssh` before restarting — a failed
  start leaves the unit rate-limited (`start request repeated too quickly`) and
  then `restart` refuses to run at all (hit live while testing this).

### Live evidence (2026-10-16)

- Fixed box: `/etc/ssh/sshd_config.d/99-root-login.conf` present,
  `sshd -T` → `permitrootlogin yes` / `passwordauthentication yes`,
  `ssh.service` `enabled` + `active`, listening on `0.0.0.0:22`,
  `faillock --user root` empty (no PAM lockout from the earlier failures).
  Probe from the workstation: `Permission denied (publickey,password)` — the
  password path is offered (before the fix: `Permission denied (publickey)`).
- Deploy-side path validated against the live CT: the exact
  `pct exec -- bash -c '…'` drop-in block reports verified OK, and the
  push-file + `chpasswd` mechanism was exercised against a throwaway user with a
  password containing `$`, backticks, quotes, spaces and a comma (set OK, user
  removed, no temp file left on either side). The live root password was left
  untouched.
- New failure branch exercised live: with a deliberately broken
  `sshd_config.d/bad.conf`, the bootstrap block **kept** the drop-in and warned
  (`sshd -t fails with AND without the drop-in - kept it`) instead of deleting
  it; after removing the breakage the same block reported
  `SSH: PermitRootLogin yes + PasswordAuthentication yes` /
  `root has a password set - ssh root@192.168.1.15 works now`.
- Prompt paths (`n`, matching pair, mismatch, empty) and the non-interactive
  generate path were unit-tested against the extracted function.

## [0.5.2] - 2026-10-16

### Fixed (the endpoint was unreachable under its own name)

- `http://hlh-ai-engine-strata.mizertech.net/` returned
  `403 {"type":"forbidden","message":"Host 'hlh-ai-engine-strata.mizertech.net'
  is not allowed (DNS rebinding protection)…"}` while
  `http://192.168.1.15/` worked — so the install looked healthy and every client
  using the name was locked out. Cause is in `serve/server.py`:
  `host_names_for()` allows loopback names, the bind address, any IP, and
  `socket.gethostname()` plus `<hostname>.local`. In this CT `gethostname()` is
  the **short** name `hlh-ai-engine-strata`; `hostname -f` is the FQDN but is
  never consulted, and the config had no `allowed_hosts` key.
- The bootstrap now writes `"allowed_hosts": ["hlh-ai-engine-strata.mizertech.net"]`
  into `/opt/strata/strata-<model>.json`, in the **same python block as the
  Phase 1+2 tuning flags** — `setup.sh` rewrites that file on every run, so a
  hand-edit never survives a rebuild. New `--allowed-hosts LIST` on both scripts
  (comma-separated, `""` = leave Strata's default, `.mizertech.net` = that domain
  and everything below, `*` = guard off), forwarded host-side → bootstrap →
  config, plus the `STRATA_ALLOWED_HOSTS` env override server.py also reads.
- Bad entries are rejected **before** the 60–90 min rebuild: `allowed_hosts_of()`
  in server.py raises `ValueError` on an entry it cannot parse and the server
  then refuses to start at all.
- New verify gate in both scripts (`[6/6]` / `[7/7]`): after `/health` is up, each
  allowed name is requested the way a client sends it —
  `curl -H "Host: <name>" http://127.0.0.1:80/health` — and anything that is not
  HTTP 200 is reported with the config path. `*` and `.domain` entries are
  skipped (neither is a Host value to send).
- Also fixed the stale "engine in `/opt/strata/engine`" summary line in both
  scripts: `setup.py engine_dir()` names the dir after the toolkit, so on this
  card it is `/opt/strata/engine-cuda12`.
- **Not yet applied to the live CT** — it needs `systemctl restart strata`
  (~6 min: 78 GB of experts + 326 s of expert-slot prefill). Either re-run the
  deploy, or patch the config in place and restart:
  `pct exec 115 -- python3 -c 'import json;p="/opt/strata/strata-iq3_s.json";c=json.load(open(p));c["allowed_hosts"]=["hlh-ai-engine-strata.mizertech.net"];json.dump(c,open(p,"w"),indent=1)' && pct exec 115 -- systemctl restart strata`

## [0.5.1] - 2026-10-16

### Fixed (SSH into LXC 115 was impossible by any method)

- **`ssh root@192.168.1.15` could not succeed.** The bootstrap installs
  `openssh-server` and stops there: Ubuntu's default
  `PermitRootLogin prohibit-password` refuses root's password (even with
  `PasswordAuthentication yes`) and no `authorized_keys` is ever installed, so
  a rebuilt CT offers `publickey,password` and accepts neither —
  `Permission denied (publickey,password)` with an empty `/root/.ssh`. The only
  way in was `ssh root@192.168.1.10` + `pct exec 115`.
- The bootstrap now writes `/etc/ssh/sshd_config.d/60-root-password.conf`
  (`PermitRootLogin yes` + `PasswordAuthentication yes`). A drop-in, not an edit
  of `sshd_config`: `sshd_config.d/*.conf` is `Include`d at the top of the main
  file so it wins, and apt keeps owning `sshd_config`. It runs `ssh-keygen -A`
  first (a fresh template may ship no host keys, and `sshd -t` then fails),
  validates with `sshd -t` — on failure the drop-in is removed and the reason
  printed, never a half-applied sshd change — restarts `ssh.service`, and
  re-reads the effective value with `sshd -T` instead of trusting the write.
- It also says out loud when root has no usable password yet
  (`passwd -S root` != `P`, the Ubuntu template default) and prints the
  `pct exec 115 -- passwd root` command, so a rebuild does not look like a
  broken SSH.
- Applied live on LXC 115 (2026-10-16) and verified: `sshd -T` →
  `permitrootlogin yes`, and a deliberate wrong-password attempt now reaches the
  password stage (`pam_unix(sshd:auth): authentication failure` +
  `Failed password for root from 192.168.1.81`) instead of being refused before
  it is even tried.
- Scope: password auth for **root** on a LAN-only box — no port-forward, no
  public name, the same trust boundary as the unauthenticated `:80` endpoint.
  Key-based login is still not provisioned (BACKLOG).

## [0.5.0] - 2026-10-15

### Added (vision — the engine can read pictures)

- **`--vision` defaults to `gpu`** (`configure-…sh: STRATA_VISION`,
  `deploy-…sh: VISION_MODE`). The IaC had always passed `--vision no`, so
  `strata-vision` was never compiled and the mmproj encoder never fetched:
  `/health` reported `"images": false`, `/v1/models` reported
  `"input_modalities": ["text"]`, and every image request died with
  `this server was started without the vision encoder` (HTTP 400).
- New flags: `--vision gpu|cpu|no` and `--vision-tokens N` on the bootstrap,
  `--vision gpu|cpu|no` and `--vision-tokens N` on the deploy script. Both are
  forwarded into the container (`--bootstrap-inside` re-parses argv inside the
  CT, so a flag that is not forwarded is silently lost). `yes` is accepted as a
  synonym for `gpu` because `setup.sh` speaks yes/no.
- What the GPU path costs here: `mmproj-Qwen3.8-Flash-Next-BF16.gguf`
  (907,543,008 B, sha256 `b1a82259…49bd0`, ISTA-DASLab) into
  `/srv/ai/models/strata/models` — **mp0, the HDD pool**, because
  `rpool/strata-models` has no room and the encoder is read once at start, not
  per token — plus a ~10–20 min `strata-vision` compile in `build-vision-cuda12`
  with the *same* `CMAKE_CUDA_ARCHITECTURES` as the engine (sm_70, CUDA 12.8),
  installed next to it in `engine-cuda12/` (`engine_dir()` picks that folder for
  toolkit 12 — not `engine/`).
  The encoder holds ~1.2 GB at 1024 image tokens → ~1,000 fewer expert slots
  (upstream: 2–8 % slower text; here the 94–95 % hit rate is the decode lever).
- Pre-flight says which of setup's three mmproj paths it takes (already in
  `<data-dir>/models` / in `--gguf-dir`, used in place / download 0.9 GB).

### Fixed

- **`deploy-…sh --model` never reached the bootstrap.** `[6/7]` pushed the
  bootstrap and ran it with only `--bootstrap-inside`, so `--model IQ3_XXS`
  seeded the SSD dataset with XXS and then packed the compiled-in default
  IQ3_S. `--model` and `--vision` are now forwarded explicitly.
- **The LXC description ignored the CLI.** `LXC_DESC` was built *before* option
  parsing, so `pct create` always wrote the default quant and vision mode. It is
  now built after validation.
- **Vision is verified, not assumed.** The bootstrap fails when no
  `strata-vision` helper is found (config `vision.exe`, else
  `engine-cuda12/strata-vision`, else `engine/strata-vision`) or when the
  config's `vision.mmproj` is not a file, and both scripts warn when `/health`
  does not report `"images": true` after start. A silent text-only fallback is
  what made this invisible for so
  long. Re-running `setup.sh` still rewrites `strata-iq3_s.json`, but the
  Phase 1+2 tuning patch runs *after* setup in the same bootstrap, so a nuke +
  rebuild keeps the tuning and now also the encoder.

### Docs

- README: new **Vision (images)** section — weights, binary, VRAM cost, the
  `--vision-tokens` / `--vision cpu` / `vram_elastic` escape hatches, and the
  post-rebuild checks. Caveat recorded: **upstream has no sm_70 vision report**
  (`NVIDIA_V100.md` / `OLDER_GPUS.md` never mention the encoder path), so the
  first rebuild with vision is an experiment, not a known-good path.

## [0.4.3] - 2026-10-12

### Changed (learned expert profile lives on the model dataset)

- **`--expert-profile` / `--expert-profile-save` are repointed from
  `/opt/strata/data/expert-profile.bin` (container rootfs) to
  `/srv/ai/models/strata/data/<quant>/expert-profile.bin` (mp0 dataset).**
  setup.sh puts it on the rootfs, so `pct destroy` deletes it; the dataset
  mount survives, so the profile now needs no snapshot at all. One directory
  per quant (`iq3_s`, `iq3_xxs`) because the profile is quant-specific
  routing — until now both configs pointed at the same file and a cutover
  would have cross-contaminated them.
  Placement costs nothing: the file is ~192 KB and 0.1.43 reads it exactly
  once at startup (`src/program/generate.cpp:3309`/`:3492`) into RAM, never
  per token, so it is not on the decode I/O path. Only the 78 GB shard pair
  needs the SSD.
- **Seeding is newest-wins, not snapshot-wins.** The bootstrap still reads
  `pre-rebuild-*/data/expert-profile.bin`, but only copies it into the
  dataset path when that path is empty or the snapshot is newer. A profile
  the engine already learned on the dataset can no longer be shadowed by an
  older pre-rebuild snapshot. The rest of `/opt/strata/data` (draft
  vocabularies, `gguf_fingerprints.json`) is still restored to the rootfs
  where the engine looks for it.

### Added

- **`fit_max_tokens: true` in the model config JSON.** The engine rejects a
  request outright when `prompt + max_tokens > context` — observed live:
  `prompt (114845 tokens) + max tokens (16244) exceeds the context (131072);
  requests are never truncated`. OpenCode reserves the full `limit.output`
  (16384) for the reply, so a long session 400s at ~115k tokens instead of
  using the window. This clamps `max_tokens` to the room left, turning that
  hard failure into a short completion.

## [0.4.2] - 2026-10-12

### Changed (engine pin 0.1.41 -> 0.1.43, ahead of the LXC 115 rebuild)

- **`STRATA_COMMIT` pinned to `7695859aa13a` (v0.1.43, tagged 2026-10-11).**
  Chosen for decode on this board: 0.1.42 is +13–16% decode on one NVIDIA GPU
  (up to +30% where the CPU outruns PCIe — the V100-over-OCuLink case), and
  0.1.43 adds +5–11% on Tesla P100 / RTX 30-series under Linux. Verified the
  Volta path survives: `STRATA_EXPERIMENTAL_SM60` is still in 0.1.43
  (`setup.py::experimental_sm60`, and the `STRATA_EXPERIMENTAL_SM60` CMake
  option guarding `cc < 7.5`), so the CUDA 12.8 sm_70 build is unchanged.
- **Answer-shape caveat:** 0.1.42 enabled two NVIDIA defaults that change
  answers slightly — `STRATA_ROUTE_TAIL_SKIP=7` and the measured PCIe share.
  Accepted deliberately (speed). To get 0.1.41-identical answers, add
  `Environment=STRATA_ROUTE_TAIL_SKIP=0` and
  `Environment=STRATA_PCIE_FRAC_DEFAULT=old` to `strata.service`.
- **`STRATA_VERSION` variable added** so the pin, the `[3/6]` log line and the
  comment block cannot drift apart.

### Added (surviving a `pct destroy`)

- **Expert-profile snapshot/restore.** `/opt/strata` is on the container
  rootfs, so `pct destroy` deletes the profile learned from real traffic
  (94.8% decode hit rate vs ~87% cold, days to climb back). The deploy script
  now tars `/opt/strata/data` onto the model dataset
  (`/srv/ai/models/strata/pre-rebuild-<ts>/`) before destroying, and the
  bootstrap restores the newest snapshot before starting the service.
  Format-safe across versions: the file is `STRP` magic + version 1, and
  0.1.43's `read_expert_profile` (`src/core/expert_cache.cpp`) still reads
  version 1.
- A pre-rebuild snapshot of the running 0.1.41 box was taken by hand at
  `/srv/ai/models/strata/pre-rebuild-20261012/` (configs, unit, logs,
  `data/expert-profile.bin` md5 `e020bae26522a5675ac981e2d7033f0d`).

### Verified (not changed)

- **Phase 1+2 tuning is already in the IaC** and reproduces the live config
  exactly — `configure-hlh-ai-engine-strata.sh` patches `--prefill auto:16384`,
  `--kv-grow`, `--adapt-async 1`, `--expert-profile-save`,
  `--expert-profile-save-every 10`, `--pool-workers 10`, `--lookup-chain 2`,
  `--prompt-cache-tail`, `--conversation-cache-mib 4096` into the setup-written
  config, and writes the tuned unit (`LimitMEMLOCK=infinity`,
  `STRATA_EXPERIMENTAL_SM60=1`, restart budget). A rebuild does not lose them.
- `.done` markers restored on the SSD IQ3_S pair and added for the HDD
  IQ3_XXS pair (they were dropped by the Phase 3 rollback path).

## [0.4.1] - 2026-10-12

### Changed (Phase 3 item 10 verdict — revert to IQ3_S)

- **Model IQ3_XXS -> IQ3_S** (intelligence over speed): XXS benchmarked
  slower (decode 39.0 warm vs 41.8–47.5; prefill 80 vs 367–779 tok/s on
  ~4k prompts) despite more slots / higher hit rate. SSD pair swapped back,
  `strata.service` restored from `bak-iq3_s` (Phase 1+2 flags intact),
  `/health` = `qwen3.8-flash-next-iq3_s` after 580 s cold load. XXS pack
  (`packs/iq3_xxs`, ~43 GB) and HDD shards kept for now.

## [0.4.0] - 2026-10-12

### Changed (Phase 3 item 10 — IQ3_XXS cutover, 3phase-tunning.md §3.3)

- **Model IQ3_S -> IQ3_XXS** (live cutover ~00:53 EDT, ~25 min downtime):
  SSD pair swapped (70.6 GiB XXS for 77.9 GiB S), re-packed from local SSD
  shards (engine build reused), Phase 1+2 flags carried into
  `strata-iq3_xxs.json`, `strata.service` repointed (old unit kept as
  `strata.service.bak-iq3_s`). Rollback intact: `packs/iq3_s` + HDD IQ3_S
  shards untouched.
- **Deploy script gaps fixed (§3.4):** `GGUF_STEM` parameterized via
  `--model`/`MODEL_QUANT`, `avail >= pair + 8G` capacity gate before seeding,
  `LXC_MEMORY` 56320 -> 58320 (live CT 115).

### Measured (live, 2026-10-12, first boot)

- Expert cache **15,658 slots** (was 12,598); `--kv-grow` honored (elastic KV
  16,384/131,072 cells in VRAM); prefill ring 384 slots; `--adapt-async`
  auto-off (needs `--resident-experts`; setup chose normal mode on 57 GB).
- Cold 58-token probe: prefill 31.1 tok/s, decode 29.6 tok/s, hit rate 86.9%.
- Rollback: copy IQ3_S pair back to `/strata-models`, restore
  `strata.service.bak-iq3_s`, `systemctl restart strata`.

## [0.3.0] - 2026-10-11

### Changed (Phase 2 tuning — 3phase-tunning.md)

- **Runtime flags** (live ad-hoc on LXC 115 + IaC in `configure`):
  `--pool-workers 10`, `--lookup-chain 2`, `--prompt-cache-tail`,
  `--conversation-cache-mib 4096` (tuned down from the plan's 8192 to
  protect the expert page cache).

### Measured (live, 2026-10-11)

- Decode **41.8–47.5 tok/s** on real traffic (baseline typical 34).
- 91k-token conversation parked/restored in ~0.4–0.7 s; follow-up request
  reused 91,334 of 92,226 tokens (892 fresh read in 5.2 s).
- Lookup chain accepted 15 of 34 chained drafts.
- Rollback: `/opt/strata/strata-iq3_s.json.bak-phase1` + service restart.

## [0.2.0] - 2026-10-11

### Changed (Phase 1 tuning — 3phase-tunning.md)

- **Runtime flags** (live ad-hoc on LXC 115 + IaC in `configure`):
  `--kv k8v4` (INT8 K + Q4_0 V, 816 vs 1056 B/cell), `--prefill auto:16384`,
  `--adapt-async 1`, `--expert-profile-save <profile> --expert-profile-save-every 10`,
  `--kv-grow` (engine auto-disabled it in this config — harmless).
- `configure`: new post-setup step patches the engine-only flags into the
  config JSON's args array (setup.sh only knows `--kv`); idempotent.
  Also fixed an `a += [...]` UnboundLocalError in the patch helper.

### Measured (live, 2026-10-11)

- Prefill **367–779 tok/s** (baseline 48–106) — 3.5–7x faster.
- Decode **43.5 tok/s warm** (baseline typical 34).
- Expert cache 12,598 slots (was 12,418); 0 major faults; hit rate
  90.3–90.6% while the learned profile re-adapts (was 94–95.5%) — watch.
- Rollback: `/opt/strata/strata-iq3_s.json.bak-0.1.0` + service restart.

## [0.1.0] - 2026-10-11

### Notes

- **Versioning reset: 0.1.0 is the working baseline.** The currently pushed
  state (deploy/configure scripts unchanged since the `1.0.4-strata` commit)
  is tagged **v0.1.0** — the starting point for the 3-phase tuning plan
  ([3phase-tunning.md](3phase-tunning.md)). The `1.0.x-strata` labels in
  commit messages and the entries below are historical.
- **Measured baseline (live LXC 115, 2026-10-11):** decode **34 tok/s**
  (typical range 26–43, thinking tokens), prefill 48–106 tok/s on fresh
  prompt reads, expert cache hit rate 94–95.5%, engine 0.1.41 on
  Qwen3.8-Flash-Next IQ3_S.

### Added

- `3phase-tunning.md` — 3-phase tuning plan from the 2026-10-11 engine audit
  (Phase 1 VRAM reclaim + prefill flags, Phase 2 CPU pool + speculation,
  Phase 3 model + hardware), with baseline table and rollback notes.

## [1.0.4-strata] - 2026-10-10

### Changed

- **LXC 115 memory 48 GB -> 55 GB.** Discovery on the live CT (2026-10-10):
  `memory.current == memory.max` (47.0/47.0 GiB) - the CT was AT its cgroup
  limit, not 30% idle. Strata pins ~26.7 GiB of experts page-locked
  (`--resident-experts` complement of the GPU cache) + ~2.7 GiB runtime; the
  remaining ~18 GiB is page cache for the mmap'd 78 GB expert GGUFs, and the
  engine log showed it evicting model cache to pin the tier plus 13M+ major
  faults / 73 GB of expert re-reads from SSD while serving. The extra 7 GB
  goes to that mmap cache (tier sizes are set by VRAM + model, not by RAM).
  Host budget (prox01, 61.9 GiB physical, no swap): leaves ~6.9 GiB for
  PVE/host (~4.5 GiB incl. kernel), CT 109 hlh-docker (cap 4, actual ~1) and
  VM 103 pbs4 (cap 4, actual ~1.1); ZFS ARC already capped at 6 GiB. CT115's
  non-reclaimable tier is fixed at ~29.4 GiB regardless of the cap (pinned
  experts are sized by the model, not the limit), so the raise cannot cause a
  host OOM - under PBS-backup/docker bursts the kernel reclaims ~5-6 GiB of
  CT115 expert page cache instead. 52 GiB would be the conservative pick;
  55 chosen deliberately to use all the headroom available.
  NOTE: IaC-only change; the live CT 115 still has 48 GB until rebuilt or
  `pct set 115 --memory 56320` (plus a reboot/balloon to take effect).

## [1.0.3-strata] - 2026-10-10

### Changed

- **Model shards moved to SSD (greenfield parity).** On 2026-10-09 the live CT
  115 was fixed by hand: the 78 GB IQ3_S GGUF shard pair was moved from the
  RaidZ1-6TB HDD pool (model load/pack crawled) to the SSD pool, and the repo
  was NOT updated — a rebuild would have regressed straight back to the slow
  HDD location. The IaC now reproduces the fast layout from scratch:
  - `deploy`: `[4/7]` ensures ZFS dataset `rpool/strata-models` (mountpoint
    `/strata-models`, override pool with `SSD_POOL=...`) and idempotently seeds
    the IQ3_S shard pair onto it (copies from `/srv/ai/models` if not already
    on SSD). LXC 115 is created with **`mp1 /strata-models,mp=/srv/ssd-models`**
    beside the existing `mp0 /srv/ai/models`.
  - `configure`: `--gguf-dir` now defaults to **`/srv/ssd-models`** (SSD bind)
    instead of `/srv/ai/models` (HDD). Packs/MTP/tokenizer stay on
    `/srv/ai/models/strata` (`mp0`) — matches the validated live config, and
    the SSD dataset has no headroom for a second 78 GB copy.
  - Docs (README exec summary, quick start, deployment model, rebuild notes)
    updated to the shards-on-SSD / packs-on-HDD split; model references
    corrected IQ2_XS → IQ3_S (the 1.0.2-era default change was never
    reflected in the README).

### Notes

- Since 1.0.2 (see git log): default model is IQ3_S from local shards, and the
  580 userspace pinning was hardened (base-match resolution + 6-package FATAL
  gate).
- The 78 GB IQ3_S shards + merged `IQ3_S.gguf` still sit on RaidZ1-6TB under
  `/srv/ai/models` as the seed source; delete them only if you no longer want
  a rebuild to be download-free.

## [1.0.2-strata] - 2026-10-02

### Fixed

- **Silent bootstrap crash in `[1/6]` (CUDA repo key 404)** — the in-container
  bootstrap fetched its GPG key from
  `https://developer.download.nvidia.com/compute/cuda/12.8/keys/cuda-12.8_prod.asc`,
  which now returns **404**. Because that `wget` ran with `-q` under
  `set -euo pipefail`, the whole bootstrap died with **zero output** — the
  deploy appeared to stop right after the base `apt-get install` finished.
  Now uses the noble repo key
  `https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/3bf863cc.pub`
  (verified to sign the ubuntu2404 repo's InRelease: "cudatools
  <cudatools@nvidia.com>", RSA fingerprint EB69 3B30 35CD 5710 E231 E123
  A4B4 6996 3BF8 63CC) and a `|| fatal` guard so any future key-fetch failure
  prints a real error instead of dying silently.

- **CUDA toolkit package name** — `cuda-toolkit-12.8=12.8.0-1` is not a valid
  apt package on noble (would have been the *next* silent crash, after the key
  fix, at `E: Unable to locate package`). The real metapackage is
  `cuda-toolkit-12-8=12.8.0-1` (dashes, not dots). The script now derives it
  from `$CUDA_MAJOR` (`cuda-toolkit-${CUDA_MAJOR//./-}`). Verified live against
  the ubuntu2404 repo's Packages index.

## [1.0.1-strata] - 2026-10-01

### Fixed

- **Template ensure (PVE 9.2)** — `[1/7]` used the nonexistent `pveam install`
  and then a filesystem check on `/var/lib/vz/template/ct/` (that directory does
  not exist on PVE 9.2; `local` vztmpl archives live under
  `/var/lib/vz/template/cache/`). Now uses `pveam update && pveam download local
  <template>` and verifies storage membership via `pveam list local`.
  Verified live: template present at `local:vztmpl/ubuntu-24.04-standard_24.04-2_amd64.tar.zst`.

  PVE 9.2 `pct create` notes (already handled by the script): template is a
  **positional** argument (`pct create <vmid> <ostemplate> ...`), the volume ID
  carries the `vztmpl/` prefix, and there is **no `--name` parameter** (passing
  one triggers a bogus `nameserver: invalid format` 400 on 9.2.20).

## [1.0.0-strata] - 2026-10-01

### Added

- **Initial release: Strata AI engine on the V100 (LXC 115, 192.168.1.15).**
  - `deploy-hlh-ai-engine-strata.sh` (host-side): host driver check (R580 580.65.06
    / CUDA 12.8 pin, greenfield `.run --dkms` path included), template ensure,
    stale LXC 115 cleanup, **V100 cutover: stop LXC 111 (hlh-ai-engine-egpu) +
    onboot 0 (config kept for revert)**, privileged LXC 115 (12 cores, 48 GB RAM,
    64 GB rootfs on RaidZ1-6TB, /srv/ai/models mp0, IP .15, onboot 1), V100
    cgroup + /dev/nvidia* bind wiring, bootstrap push + run.
  - `configure-hlh-ai-engine-strata.sh`: CUDA 12.8 (final sm_70 toolkit) +
    userspace 580.65.06 apt-pinned with exact-match FATAL gate, Strata 0.1.32
    pinned `c499bd1`, engine build **`-DSTRATA_EXPERIMENTAL_SM60=ON`** (Volta
    sm_70 community path, Strata #295/#236), IQ2_XS install (~68 GB download +
    pack) into /srv/ai/models/strata, 128 K context / int8 KV / vision off,
    systemd `strata.service` on port 80 (drop-in for the old llama.cpp :80
    endpoint).

### Notes

- Strata requires CUDA 12.x for sm_70 (CUDA 13 dropped sm_60/sm_70) and driver
  ≤ R580 (590+ drops Volta). Host stays on 580.65.06 / 6.14.11-9-pve.
- Performance is below Strata README benchmarks (cc 7.0 experimental build,
  Gen3 x2 link) — see README.
