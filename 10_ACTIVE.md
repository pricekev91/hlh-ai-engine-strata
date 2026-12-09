# TODO

Active items in progress. These are the current focus areas.

## Active (V100 LXC 115 Strata sm_70) — nuke/rebuild on Strata **0.2.28** (Qwen 0.1.73 + q4-lite 0.1.74) + Qwen4-35B-A3B

- [x] **Qwen4-35B-A3B weights staged** — 2026-12-05, prox01
  `/srv/ai/models/Qwen4-IQ3_XXS/` (HDD pool, ~30 GB, byte-verified):
  `unsloth/Qwen4-35B-A3B-GGUF` UD-IQ3_XXS pair (17.2 GB trunk + 11.5 GB PLE
  shard), `mmproj-BF16.gguf` (vision), `MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf`
  (draft layer). Not on the SSD — `rpool/strata-models` keeps the IQ3_S pair;
  the 17 GB trunk should sit fully resident in the 32 GB card, so HDD only
  costs load time, not decode.
- [x] **Pin bumped 0.2.23 → 0.2.28** (`e654c31512de`, tagged 2026-12-05;
  Qwen engines 0.1.73, Qwen4 engine `strata-q4-lite` 0.1.74) — 2026-12-06,
  **first pin with Qwen4 support** (landed day-0 in 0.2.26). Scoped review
  **PASS** against a full checkout of the tag (flags, setup option surface,
  `--family qwen4`, terminal/ layout, SM60 gate, and confirmed sm_70 paths
  inside q4lite: TC prefill default on sm_70+, `L32_VOLTA_PATH` WMMA MoE).
  **Aged 1 d — under the 7-day floor** (second deliberate exception; no
  older tag can load Qwen4). CHANGELOG 0.6.0.
- [x] **Deploy 0.2.28 — DONE 2026-12-08** (nuke deploy; backup at
  `/srv/ai/models/strata/pre-rebuild-20261208-122158`). The two aborted 0.2.23
  attempts are folded into history below; this rebuild carried 0.5.9-0.5.11 +
  the Qwen4-capable tree in one pass. IQ3_S came up first, then the manual
  Qwen4 switch below replaced it as the serving model. The deploy still
  reseeds the base IQ3_S pair onto `/strata-models` when run — the Qwen4
  install later repurposed the SSD for its trunk+PLE (see next item).
- [x] **Qwen4 bring-up — DONE 2026-12-08, on UD-Q4_K_XL (not the staged
  IQ3_XXS)**. Installed through the 0.2.28 Terminal installer from
  `/srv/ai/models/Qwen4-Q4_K_XL/` (packed to
  `/srv/ai/models/strata/packs/qwen4-35b-a3b-ud-q4_k_xl`, prepared
  `trunk40.gguf` + expert profile in `models/strata/models/qwen4-35b-a3b/`).
  Files then moved to the SSD: `/srv/ssd-models/qwen4-35b-a3b/` (`trunk40-
  UD-Q4_K_XL.gguf` + the `-00002` PLE shard; `/strata-models` now 34G/87G).
  The IQ3_XXS pair stays staged on the HDD (`/srv/ai/models/Qwen4-IQ3_XXS/`)
  for an A/B later. Service:
  `strata.service → serve/server.py --config /opt/strata/terminal/strata-qwen4-35b-a3b-ud-q4_k_xl.json`,
  q4-lite engine **0.1.77** (component, CUDA 12), `--expert-cache auto --kv
  int8 --kv-resident 32768 --max-context 262144 --vision --spec 2`,
  drafting **off**, effort **high** (MTP turned on later — next item).
  Live state confirmed in the log: **expert cache 10240/10240 slots = 19.92
  GiB, every expert on the GPU** (R4 hit path, zero CPU prefill share);
  **7,734 MiB VRAM free** with everything loaded; PLE table 10.7 GiB locked
  in RAM (49 s); KV 32k of 262k cells resident (2.58 GiB pinned RAM); vision
  tower loads **on the CPU** (12 threads, 4.5 s) — `"gpu": false` in the
  config; RAM 38/56 GB used.
  **First bench (2026-12-08, via /v1/chat/completions):** short decode
  **65.2 tok/s** (129 tok in 1.98 s incl. 38-tok prefill; IQ3_S baseline was
  41-54); long prompt **5,528 tok prefill in 3.89 s ≈ 1,560 tok/s**
  (IQ3_S was 367-779 warm / 110-120 cold at 60-79k); vision works —
  `reasoning_effort: off` answered a synthetic image in 0.7 s, `/health`
  `images: true`.
- [x] **MTP drafting — DONE 2026-12-08; ON in the live config.** The BF16 MTP
  head was fetched/packed on the box (`tools/mtp_fetch.py` →
  `mtp_pack.py --experts q8_0` → `mtp_rt.py`), giving
  `prepared/UD-Q4_K_XL/mtp-rt/` (`dense.bin` 66 MiB + `experts.bin` 816 MiB).
  Live config keys: `qwen4_mtp: <…>/mtp-rt`, `qwen4_mtp_mode: "on"`,
  `qwen4_mtp_spec: 3`; the install's `"mtp": false` **must be removed** or it
  vetoes the sidecar. Engine args become `--mtp <rt> --spec 3 --spec-min-p
  0.5` (the plain `--spec 2` is dropped), 928 MiB VRAM, `drafting: mtp`,
  spec window 12 (MTP up to 3 + lookup). Acceptance **788/884 drafts (89%)**.
  **Bench (same prompts, one restart per arm, client wall):**

  | Arm | decode 500 tok (eff off) | thinking 129 tok | prefill 5.5k | vision warm, 72 tok |
  |---|---|---|---|---|
  | **Qwen3.8-Flash-Next IQ3_S** (baseline, historical) | 41-54 † | — | 367-779 ‡ | on (GPU), not timed |
  | Base | 94.5 | 70.0 | 1.3-1.5k | 0.31 s (CPU) |
  | **MTP** | **138.6 / 152.5 / 161.4** | 78.7 / 110.3 / 133.5 | 1.3-1.5k | 0.24-0.27 s (CPU) |
  | Vision GPU | 97.1 | 76.1 | 1.3-1.5k | 0.23 s (GPU) |
  | MTP + Vision GPU | 154.9 / 160.2 | 123.8 / 135.3 | 1.3-1.5k | 0.24-0.33 s (GPU) |

  † QFN IQ3_S decode: 41.8-47.5 tok/s typical, 54.4 at 75K ctx (0.5.4 bench),
  39.1-54.7 spread; measured on the 0.2.11-0.2.23 line (engine 0.1.57-0.1.70),
  not the 500-token effort-off test. QFN also ran **vision-on** (`--vision
  gpu`, the IaC default since 0.5.0), so that decode sample includes the
  resident GPU encoder (~1.1-1.4 GB, ~850 expert slots, ~3-5% on 16 GB cards
  upstream); no image-latency samples were kept. ‡ QFN IQ3_S prefill,
  2026-10-11: 3,425 tok in 9.3 s (368 tok/s), 80,505 tok in 103 s (782); the
  0.5.4 long-context ladder measured 567-589; not the 5,529-token test (it
  predates 0.5.0 vision, but text prefill is unaffected by the encoder).
  IQ3_S ran with the expert cache split VRAM/RAM (12.6-15.7k slots, ~90% hit)
  vs Qwen4 all-resident. The pair is not resident on the SSD between tests; it
  was temporarily re-seeded for the 2026-12-09 A/B below.

  MTP gives **~1.5-1.6x decode**, ~1.4x on thinking text; prefill is unchanged
  (noise ±12% between restarts). Engine-internal decode in the log is
  ~179 tok/s — the client figure carries ~0.3-0.6 s of per-request
  parking/overhead. **Vision-GPU verdict: not worth it here.** The
  `strata-vision` CUDA reader does load on the V100 (`vision.gpu: true` →
  `--gpu`, tower on GPU, 907 MiB, server adds `--vram-elastic`), but on a
  realistic 340-token image warm is **0.37 s GPU vs 0.36 s CPU**, and the GPU
  tower loads lazily on the first image (**6.3 s** vs CPU's ~2.4 s, tower
  preloaded at start). Keep the default CPU tower. Every arm read the 5x7
  pixel-font "42" correctly at both sizes — the earlier "4" was the 3x5/16 px
  test image, not a model error.
- [x] **QFN 3.8 vs Qwen4 apples-to-apples — DONE 2026-12-09.** QFN 3.8 IQ3_S
  was re-seeded to the SSD (it cannot run at spec from the HDD: 1-2 tok/s),
  measured in two arms, then removed; the Qwen4 SSD pair, unit and config were
  restored and **SHA-256 verified**. Same harness inside the CT
  (`/root/bench.py`, engine-log timings): 3x 520-token decode
  (`reasoning_effort: none`), 129-token thinking, a fresh 5.5k prefill, and
  224x224 / 1200x900 images cold+warm. Engine tok/s:

  | Arm | decode 520 tok | thinking 129 | prefill 5.5k | vision warm small/large | drafts |
  |---|---|---|---|---|---|
  | QFN 3.8 IQ3_S base (no MTP) | 53.9 / 54.4 | 29.2 | 379 | 0.49 / 0.53 s | 5.8% |
  | QFN 3.8 IQ3_S MTP (`--spec 4`) | 118.5 / 120.5 | 30.4 | 381 | 0.42 / 0.41 s | 95.8% (decode 99.7%) |
  | **Qwen4 UD-Q4_K_XL MTP (live)** | **183.5 / 184.3 / 185.5** | **147.3** | **1,595** | **0.14 / 0.15 s** | 90.0% |

  Verdict: Qwen4 is **1.53x** QFN-MTP decode, **4.8x** on reasoning tokens,
  **4.2x** on prefill. QFN on the current engine beats its old 41-54 record
  (54 base / 120 MTP), but its reasoning tokens stay ~30 tok/s even with MTP
  (~70% acceptance there; 99.7% on the repetitive decode test). QFN's
  1024-token vision budget spends ~3x the prompt tokens on the large image
  (1,025 vs Qwen4's 338). Restore verified: unit `1c9ce6…`, config `5be26e…`,
  SSD `419b93…`/`669b6a…`; `/health` qwen4, MTP loaded, 10,240/10,240 experts,
  25,848 MiB VRAM. Laptop reference (Q4 IQ2_S, RTX 2060 6 GB): 47.5 decode,
  525 prefill, 0.44/0.40 s warm vision. **Gotcha:** a native IQ pack must keep
  `--spec T` (T>=2) even with MTP off, or the engine refuses to start.
- [ ] **Qwen4 tuning candidates (open)** — (a) context 262,144 → 1M (UD GGUF
  limit upstream) once long-context behaviour is checked; (b) A/B UD-Q4_K_XL
  vs the staged UD-IQ3_XXS; (c) once the config shape is final, add `q4_*`
  registry entries to `strata-switch-model.sh` (sizes + HF paths already known
  — CHANGELOG 0.6.0 § Not done), and restore the abliterated fine-tune or
  retire that branch. MTP and vision placement are settled above.
### Superseded 0.2.23 history (kept for context — the 0.5.8/0.5.9/0.5.10 script fixes stay in the tree and run in the 0.2.28 deploy)

- [x] **Pin bumped 0.2.11 → 0.2.23 + both layout/rollback fixes** —
  CHANGELOG 0.5.8: venv, `serve/server.py`, `tools/`, `strata-*.json`,
  `data/` and the compiled `engine-cuda12/` all live under
  `/opt/strata/terminal/` since upstream 0.2.16; all three scripts resolve
  both layouts, and the `STRATA_COMMIT` override now actually crosses
  `pct exec`.
- [x] **Two 0.2.23 deploy attempts aborted** (context for the fixes they
  produced, both long since in the tree):
  - 2026-12-01 14:27, aborted at `[4/7]`: the purge of `/strata-models`
    succeeded but the seed's space gate read a **stale `zfs available`**
    (8.6G while the purge had just freed 83.9 GB) and refused to copy.
    Fixed in **0.5.9** (wait for ZFS to report freed space + pre-purge
    projection + always reseed the base pair).
  - 2026-12-01, died at `[5/6]`: expert-profile seed aborted with
    `data_dir: command not found`, before the systemd unit was written.
    Fixed in **0.5.10**. The 0.2.28 deploy re-runs the whole flow clean.

## Active (V100 LXC 115 Strata sm_70) — nuke/rebuild on Strata 0.2.11 (engine 0.1.57)

- [x] **Pin bumped 0.1.43 -> 0.2.11 (`0bdcef468`, engine 0.1.57)** — first bump
  under `docs/UPGRADE_POLICY.md` (7-day-old tag; scoped review PASS, CHANGELOG 0.5.5).
- [x] **LXC 115 rebuilt on 0.2.11** — 2026-11-12 ~09:46; `/health` serving
  `qwen3.8-flash-next-iq3_s`, `images: true`. Note: the rebuild hit the seed
  deadlock (foreign pair on the SSD, CHANGELOG 0.5.6) and needed the purge;
  0.5.6 fixes it in the IaC.
- [ ] **Clean redeploy from the 0.5.6 tree + record before/after bench** —
  `cd /root/git/hlh-ai-engine-strata && git pull &&
  ./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes` (this also
  installs `strata-switch-model.sh` and resets `active.json`), then re-run the
  0.5.4 bench ladder and log decode/prefill/hit-rate deltas here.
  Rollback if 0.2.11 misbehaves: `STRATA_COMMIT=7695859aa13afb248bdb4d36f9b2e95707db079d ./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes`.

## Active (V100 LXC 115 Strata sm_70) — rebuild on Strata 0.1.43

- [x] **Nuke and rebuild LXC 115 on Strata 0.1.43 + vision** — DONE 2026-10-16
  (~01:25 CT boot, strata.service active 01:48). Ran
  `./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes` from the repo
  checkout on prox01.
  Verified after: `strata.service` active, `/health` =
  `qwen3.8-flash-next-iq3_s`, **`"images": true`**, `strata-vision` started and
  `warmed up at 1024 image tokens in 1.5 s` (helper
  `/opt/strata/engine-cuda12/strata-vision`, mmproj in
  `/srv/ai/models/strata/models`), expert profile loaded from the dataset
  (`24576 ranked pairs`, `pre-filled 11920 of 11920 slots from the profile in
  326.9 s; slot 0 verified`), and the Phase 1+2 tuning flags are all present in
  the `engine started:` line.
  **First Volta vision measurement (upstream has no sm_70 vision report):**
  expert cache **11,920 slots / 22.55 GiB** vs the 12,598-slot text-only
  baseline — **678 slots (−5.4 %)** lost to the encoder + `--vram-reserve-mib
  700`; card now at 32,282/32,768 MiB. Hit rate 91.8–94.8 % (mostly 92–93 %)
  vs 94–95 % baseline; decode samples 39.1–54.7 tok/s. Inside the ±5 % band, so
  `--vision gpu` stays the default — no `--vision-tokens`/`--vision cpu`
  fallback needed.
  Rollback if 0.1.43 misbehaves: `STRATA_COMMIT=fb58e0dbc8399662c0e47c76578c6e878b14f6cf ./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes`
  Rollback if vision breaks the text path: `./deploy-hlh-ai-engine-strata.sh --skip-host-driver --vision no --yes`
- [x] **SSH into the CT** — the rebuilt CT had **no working SSH path at all**
  (`ssh root@192.168.1.15` → `Permission denied (publickey,password)`). The 0.5.1
  fix did **not** survive a rebuild: its `sshd -t` gate deleted the drop-in
  (dpkg stops `ssh.service` + `ssh.socket` mid-apt, `RuntimeDirectory=sshd`
  removes `/run/sshd`, so the test fails on an unrelated missing dir — journal:
  `Closed ssh.socket` at 03:01:38, `sshd_config.d` left empty, `sshd -T` →
  `without-password`), and nothing in the deploy ever set a root password, which
  Ubuntu templates leave unset. Fixed live 2026-10-16 (drop-in
  `/etc/ssh/sshd_config.d/99-root-login.conf`, `systemctl enable ssh`,
  `sshd -T` → `permitrootlogin yes`, listening on `:22`, probe from the
  workstation answers `Permission denied (publickey,password)`) and in the IaC
  (0.5.3): the deploy script sets the root password (`--root-password` /
  `LXC_PASSWORD` / prompt / generated) and applies the drop-in host-side right
  after `pct start`, before the bootstrap. The live CT's root password was set
  by hand (`pct enter 115` → `passwd root`); keys are still not provisioned
  (BACKLOG).
- [ ] **FQDN access is blocked by Strata's DNS-rebinding guard** — reaching
  `http://hlh-ai-engine-strata.mizertech.net/` returns
  `403 {"type":"forbidden","message":"Host 'hlh-ai-engine-strata.mizertech.net' is not allowed"}`
  while `http://192.168.1.15/` works. Cause: `host_names_for()` allows
  loopback, the bind address, IPs and `socket.gethostname()` + `<hostname>.local`
  — in the CT that is the **short** name `hlh-ai-engine-strata`, not the
  `hostname -f` FQDN — and the config has no `allowed_hosts` key.
  **IaC fixed 2026-10-16 (CHANGELOG 0.5.2):** the bootstrap writes
  `"allowed_hosts": ["hlh-ai-engine-strata.mizertech.net"]` into the config in
  the same block as the tuning flags (`setup.sh` rewrites that file), both
  scripts take `--allowed-hosts`, and `[6/6]`/`[7/7]` now probe each name with
  `curl -H "Host: …" /health` so a greenfield install cannot ship locked-out.
  **Live CT still pending** — needs a strata restart (~6 min: 78 GB experts +
  326 s slot prefill):
  `pct exec 115 -- python3 -c 'import json;p="/opt/strata/strata-iq3_s.json";c=json.load(open(p));c["allowed_hosts"]=["hlh-ai-engine-strata.mizertech.net"];json.dump(c,open(p,"w"),indent=1)' && pct exec 115 -- systemctl restart strata`
  Verify: `curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: hlh-ai-engine-strata.mizertech.net' http://192.168.1.15/health` → 200.
- [x] Engine pin bumped 0.1.41 -> **0.1.43** (`7695859aa13a`) in
  `configure-hlh-ai-engine-strata.sh`. Volta sm_70 path confirmed still present
  in 0.1.43. Note `STRATA_ROUTE_TAIL_SKIP=7` is now on by default and changes
  answers slightly — see CHANGELOG 0.4.2 for how to turn it off.
- [x] Pre-rebuild rescue: `/opt/strata` configs, unit, logs and
  `data/expert-profile.bin` copied to
  `/srv/ai/models/strata/pre-rebuild-20261012/` (survives `pct destroy`).

## Active (V100 LXC 115 Strata sm_70) — Phase 3: IQ3_XXS cutover

- [x] **IQ3_XXS cutover** — DONE 2026-10-12 ~00:53 EDT (runbook `3phase-tunning.md`
  §3.3 with two corrections: `--family qwen` not `qwen3.8-flash-next`, `--gpu 0`
  not `cuda`). Downtime ~25 min (stop 00:28, health OK 00:53; rsync 10.4 min +
  pack ~2 min + load ~160 s). `/health` = `qwen3.8-flash-next-iq3_xxs`, chat +
  `/v1` round-trip OK.
- [x] IQ3_XXS shard pair downloaded to `/srv/ai/models/IQ3_XXS/` on prox01
  (28.5 min, ~44 MB/s; 47,039,860,096 + 28,800,138,432 B verified).
- [x] Setup `--low-ram auto` chose NORMAL mode for IQ3_XXS on 57 GB RAM
  (42.9 experts + 10 headroom = 52.9 < 57, so no `--resident-experts` flag —
  the runbook's resident-mode expectation was wrong). Consequences in
  `strata-iq3_xxs.log`: `--adapt-async 1` auto-off (needs resident mode),
  `--kv-grow` HONORED (elastic KV: 16,384 of 131,072 cells in VRAM),
  prefill ring 384 slots. First boot: **15,658 expert slots** (was 12,598),
  cold 58-token probe 29.6 tok/s decode / 86.9% hit rate.
- [ ] Hard constraint (do not skip): `rpool` is the host's only SSD (128 GB
  NVMe, boot pool) with **9.45G avail** and `rpool/strata-models` already at
  77.9G. The IQ3_S and IQ3_XXS pairs **cannot coexist on the SSD** — the old
  pair must go before the new one lands. `Raid0-2TB` looks free (1.81T) but is
  two spinning HDDs; useless for shards. Keep `packs/iq3_s` (49G) and the HDD
  copies of the IQ3_S shards for rollback.
- [x] Fix before cutover (`3phase-tunning.md` §3.4) — DONE 2026-10-12:
  `GGUF_STEM` parameterized via `--model`/`MODEL_QUANT` (Q2_0|IQ2_XS|IQ3_XXS|IQ3_S),
  `avail >= pair + 8G` capacity gate added, `LXC_MEMORY` 56320 -> **58320** (live).
- [x] A/B verdict 2026-10-12: **reverted to IQ3_S** (intelligence over speed).
  IQ3_XXS measured slower — decode 39.0 tok/s warm vs 41.8–47.5, prefill
  80 tok/s on a 4.6k prompt vs 367–779 — despite 15,658 slots and 96.8–97.4%
  hit rate; the smaller quant's CPU dequant cost outweighs its PCIe savings
  on 12 cores. Rollback ~15 min (SSD re-seed + cold load 580 s); service
  restored from `strata.service.bak-iq3_s`, XXS config/unit kept as
  `strata-iq3_xxs.json(.bak-base)` / `strata.service.bak-iq3_xxs`.

## This Week

- [ ] Watch stability (strata.service restarts, ZFS page-cache cold loads,
  any sm_70 kernel issues in `dmesg`).
- [x] **Baseline change: 24-core CT + 256K context** — DONE 2026-10-22 (IaC
  0.5.4). `pct set 115 -cores 24` applied live (the old 12-core allocation only
  exposed 9 physical cores; the engine pins one expert-pool worker per physical
  core), `--max-context 131072 -> 262144`, `--pool-workers 10 -> 13`. Live
  probe: 75,531-token prompt loaded clean (RAM 39/56 GB, VRAM 32.3/32.8 GB),
  decode 54.4 tok/s at 75K ctx. Extended before/after ladder (12C/128K vs
  24C/128K vs 24C/256K, prompts to ~120K) run 2026-10-22 — see CHANGELOG 0.5.4.
- [ ] Expert profile re-adapt: hit rate sits at 89.7% vs the 94–95.5% baseline
  after Phase 1/2 — confirm it climbs back over the next days.
- [ ] Decide 111's fate: keep as revert fallback (onboot 0) or retire the
  LXC entirely once Strata proves itself.

## Superseded (kept for revert context)

- [x] **Cutover run** (`./deploy-hlh-ai-engine-strata.sh --yes`) — executed.
  LXC 115 runs Strata at 192.168.1.15 (onboot 1); LXC 111 (hlh-ai-engine-egpu,
  llama.cpp) is stopped with onboot 0 as the revert path.
- [x] Post-cutover verify: `strata.service` active, `/health` ok
  (`qwen3.8-flash-next-iq3_s`, loaded, 131072 ctx), chat + OpenAI `/v1`
  round-trips working. Measured decode 34 -> 43.5 -> 41.8–47.5 tok/s across
  Phase 1/2 (see CHANGELOG 0.1.0–0.3.0). README's 50–95 tok/s remains
  optimistic for cc 7.0 + Gen3 x4 OCuLink.
