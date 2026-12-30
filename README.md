# pyrua-v6-text-samples

Text-only trainable trajectory indexes and stratified samples from the frozen `V6-Official-v1.0` PyRUA-Coder training snapshot (`2,419` unique deduplicated trajectories: `1,369` LIBERO + `1,050` RoboDojo).

No PNG frames are included in this repository. Images are represented strictly by their 64-character SHA-256 content hashes in `initial` and `trace[*].images`.

## Files

### Full Trainable Text Indexes (`tar.gz`, no images)

- `data/v6_official_v1_0_nodup.jsonl.tar.gz` (`12.38 MiB` compressed / `77.92 MiB` uncompressed) — full deduplicated `V6-Official-v1.0` training index (`2,419` unique trajectories: `1,364` LIBERO pos + `5` LIBERO long neg + `1,030` RoboDojo pos + `20` RoboDojo long neg)
- `data/v6_official_v1_0_balanced.jsonl.tar.gz` (`18.12 MiB` compressed / `98.21 MiB` uncompressed) — tiered difficulty-balanced variant (`2,963` trajectories: `1,369` LIBERO + `1,594` RoboDojo)
- `data/dataset_manifest_v6_official_v1_0.json` — dataset manifest (counts, per-task distribution, purity & zero-leakage audit metadata)
- `data/SHA256SUMS` — SHA-256 checksums for the archives and manifest

Extract with:

```bash
tar -xzf data/v6_official_v1_0_nodup.jsonl.tar.gz
tar -xzf data/v6_official_v1_0_balanced.jsonl.tar.gz
```

### Quick-Browse Stratified Samples (20 trajectories, uncompressed)

- `data/libero_10.jsonl` — 10 LIBERO trajectories (9 positive across all 4 base suites and all 4 PRO perturbation types + 1 long honest-fail negative anchor)
- `data/robodojo_10.jsonl` — 10 RoboDojo trajectories (9 positive spanning difficulty tiers S1–S7 + 1 long honest-fail negative anchor)
- `data/combined_20.jsonl` — All 20 samples concatenated
- `data/samples_index.json` — Lightweight metadata index (without prompts/traces)

## Record Schema

Each line in the `.jsonl` files is one trajectory object:

- `name`, `domain` (`libero` or `dojo`), `pool`, `is_negative`
- `suite`, `task`, `seed` / `layout_id`, `state`
- `prompt` — unified `pyrualean` system prompt & embodiment specification
- `initial` — list of initial camera frame SHA-256 hashes (no image bytes)
- `trace` — list of turns, each containing:
  - `plain` — Python code emitted for that turn (`robo.*` API)
  - `result` — execution cell index and `stdout`
  - `images` — list of observation SHA-256 hashes returned in that turn
  - `supervised` / `finish_args` (when present)

## Sample Breakdown

### LIBERO (10)

| # | Suite | Task | Pool | Negative | Turns | Image Refs |
| :--- | :--- | :--- | :--- | :---: | ---: | ---: |
| `libero_01` | `libero_spatial` | `8` | `libero_v3_pure_official` | no | 6 | 8 |
| `libero_02` | `libero_object` | `1` | `v5_clean_visual_backfill` | no | 4 | 2 |
| `libero_03` | `libero_goal` | `3` | `item390_cap_prim_120` | no | 4 | 4 |
| `libero_04` | `libero_10` | `6` | `libero_v3_pure_official` | no | 10 | 15 |
| `libero_05` | `libero_10` | `5` | `item390_cap_prim_120` | no | 3 | 3 |
| `libero_06` | `libero_10_lan` | `5` | `rft_iter3_b1to4_onpolicy` | no | 4 | 5 |
| `libero_07` | `libero_spatial_object` | `8` | `libero_v3_pure_official` | no | 6 | 8 |
| `libero_08` | `libero_object_swap` | `3` | `rft_iter3_b1to4_onpolicy` | no | 4 | 2 |
| `libero_09` | `libero_10_task` | `2` | `item390_cap_prim_120` | no | 5 | 5 |
| `libero_10` | `libero_10` | `libero_10/1` | `B` | yes | 19 | 6 |

### RoboDojo (10)

| # | Task | Pool | Negative | Turns | Image Refs |
| :--- | :--- | :--- | :---: | ---: | ---: |
| `robodojo_01` | `stack_blocks` | `h347_l20` | no | 11 | 13 |
| `robodojo_02` | `classify_objects_by_language` | `item337_clean` | no | 9 | 11 |
| `robodojo_03` | `arrange_largest_number_random` | `h347_l20` | no | 6 | 8 |
| `robodojo_04` | `pack_objects_into_box` | `h347_l20` | no | 17 | 25 |
| `robodojo_05` | `fasten_screws` | `h347_l20` | no | 12 | 14 |
| `robodojo_06` | `fold_clothes` | `h347_l20` | no | 12 | 13 |
| `robodojo_07` | `pour_liquid_into_cup` | `h347_l20` | no | 8 | 4 |
| `robodojo_08` | `pick_from_conveyor_by_image` | `h347_l20` | no | 15 | 23 |
| `robodojo_09` | `play_tic_tac_toe` | `item337_clean` | no | 12 | 14 |
| `robodojo_10` | `fill_egg_holder` | `dojo_item347_long_neg` | yes | 15 | 17 |
