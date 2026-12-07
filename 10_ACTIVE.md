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
- [ ] **Deploy 0.2.28 (this supersedes the two aborted 0.2.23 attempts —
  one rebuild carries 0.5.9-0.5.11 + Qwen4 capability) + record
  before/after bench** — on prox01:
  `cd /root/git/hlh-ai-engine-strata && git pull && ./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes`
  (~10-40 min engine compile, pack from the SSD shards, no model download).
  `[4/7]` **always purges** `/strata-models` and copies the **base** IQ3_S pair
  from `/srv/ai/models/IQ3_S/`, so the uncensored/abliterated fine-tune this
  CT ran from 2026-10-23 does **not** survive a deploy — that is deliberate
  (consistent rebuilds, CHANGELOG 0.5.9).
  After it is up: `/health` (`images: true`), one real picture through
  `/v1/chat/completions`, the 0.5.4 bench ladder, expert hit rate — deltas
  here. **Note the Qwen engine itself moved 0.1.70 → 0.1.73 in this bump**,
  so the IQ3_S baseline numbers get re-measured, not assumed.
  Back to the fine-tune afterwards: `/srv/ai/models/strata-switch-model.sh --to iq3_s_abliterated`.
  Rollback if 0.2.28 misbehaves: `STRATA_COMMIT=4560d03793482ef367294cfbd86a4df8d5679e72 ./deploy-hlh-ai-engine-strata.sh --skip-host-driver --yes`
- [ ] **Qwen4 bring-up on the running CT (manual, after the baseline passes)** —
  install from the staged files (upstream 0.2.28 Terminal: `strata scan
  /srv/ai/models/Qwen4-IQ3_XXS` / install-your-own-files, family `qwen4`,
  pictures via the UD mmproj; context up to 1M for UD GGUFs, drafting MTP is
  one flag). Expect: trunk fully resident in VRAM, PLE mmap in RAM, zero
  expert swap, 3B active → decode should beat the IQ3_S baseline. Then
  decide whether `strata-switch-model.sh` grows `q4_iq3_xxs` registry
  entries (sizes + HF paths are already known — CHANGELOG 0.6.0 § Not done).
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
