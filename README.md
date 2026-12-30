# Crashlink paired recovery for skill callbacks, traversals and local variables

**20,404 of 20,404 functions pass (100.0000%).** Rebuilding with the new stage recovered 14 of 14 previously partial functions. The full scorer records for the other 20,390 functions were unchanged. The series has now recovered 538 of the original 538.

| Result | Previous | Current | Change |
|---|---:|---:|---:|
| Exact | 12,737 | 12,737 | +0 |
| Equivalent | 7,653 | 7,667 | +14 |
| Passing | 20,390 | 20,404 | +14 |
| Partial | 14 | 0 | -14 |
| Missing | 0 | 0 | +0 |
| Unsupported | 0 | 0 | +0 |

Each named method counts once. An exact verdict requires identical assembly listings and a successful signature check. Equivalent functions also pass the signature check but have different listings. The screening CSVs show raw opcode similarity. In the full comparison the scorer sets the score to 1.0 for either successful verdict. See `compare_pair` and `ScoreOneResult` in the pinned scorer's `crates/equiv/src/score.rs`. The combined pass rate includes exact and equivalent matches. This is a bytecode comparison. Gameplay and runtime behavior were not tested.

The standard project filter includes `src/game` and excludes the separate vendor tree. Excluding `libs.*` and `spine.*` by namespace within that tree leaves 19,649 of 19,649 passing, with 0 remaining. See `checks/scopes.csv`.

## Integration

Apply one patch and use the harness in this directory. Use `crashlink-combined.patch` on the clean pinned revision, or `crashlink-skills.patch` on the previous 20,390-pass slots series. Both paths use the new `crashlink/pseudo/paired/skill_recovery.py` module. The earlier stages and their two Haxe support modules remain in use. This stage adds no new support modules.

The opt-in stage proposes project-specific Haxe edits. It verifies the input method hash, original bytecode digest, signature and normalized body. The harness validates candidate hashes before applying edits. These recipes were developed against the supplied image and pinned source. They apply automatically to the recorded pairs. A source change may require a new recipe. No change is made to normal decompilation, compiler settings or the scorer.

Two fixes illustrate why short differences can matter. The compiler assigns storage to locals passed by reference. An earlier bit test in the level update changed which value occupied a later reference slot. In the defensive skill callbacks a color blend needs a single interpolation fraction shared across three channels. The viewport update needed a larger reconstruction of traversal logic and the order of its field reads. See the per-method table for the other changes.

## Verification

Across all stages, 538 body edits affect 537 distinct methods. Two stages update `Dooku.pickBestTeleportPoint`, and a callee change also makes `Dooku.startAction` pass. The 538 recoveries come from comparing function verdicts.

A prior replay reproduced all 2,065 source files byte for byte. A fresh checkout with the combined patch produced the full new build. A separate source audit checked every source file and every edit outside the selected methods. The loot generator requires one field declaration change in `Data.hx`. `Level_specificLoots_kind.NAMES` contains five string literals. Compiling the field as `Array<String>` removes an otherwise unavoidable array conversion at the call site in the tested variants. The input and output SHA-256 digests cover the entire module. `prepare_support` runs only for a plan selecting `level.LootGen.generate`. Discovery against the prior build and extraction from the new replay produced identical screening records. Every accepted method also passed full comparison with the original image. See `checks/screen-vs-full.csv` for individual verdicts and instruction counts.

The development run recorded 537 compiled evaluations on 14 methods over 146 batches, some sharing a compiler job. The source scan covered all 14 methods. The compiled evaluations include rechecks of earlier experiments. In `checks/variants.csv`, source hashes cover method text. The `loot_name_table` column tracks the separate declaration used for each loot trial. The final comparison covered all 20,404. Recursive verification checked 538 previously or newly recovered parents and 4,751 nested occurrences, including 426 nested occurrences in this stage. Prior strict records stayed unchanged.

The selected suite passed 472 tests. The 18 skipped tests require a HashLink runtime, which was unavailable. All four alignment tests passed. See `checks/tests.log`, `checks/alignment-tests.log` and `checks/strict-comparison.log`. Patches contain Haxe fragments. The archive excludes the full project, original image, compiler and rebuilt executable.

## Verified changes

| Method | Full verdict | Nested occurrences | Repair |
|---|---|---:|---|
| `Viewport.update` | equivalent | 0 | Restore five traversals, the original flag tests and the evaluation order of compound assignments. |
| `en.Hero.fixedUpdate` | equivalent | 0 | Restore traversal branches and preserve reference argument lifetimes during the fixed update. |
| `en.Mob.initSkills` | equivalent | 42 | Restore skill bindings, local captures and argument lifetimes. |
| `en.Mob.onDie` | equivalent | 7 | Recover random branches and lift the grenade callback captures. |
| `en.mob.AmazonTactic.initSkills` | equivalent | 24 | Recover collision helpers and preserve branch evaluation in the nested callbacks. |
| `en.mob.BoilerRoom.initSkills` | equivalent | 68 | Restore the captured mutable flag and preserve callback evaluation order. |
| `en.mob.boss.Dooku.initSkills` | equivalent | 72 | Recover the typed Boolean grid, nullable color input and order of direction calculations. |
| `en.mob.boss.DookuBeast.initSkills` | equivalent | 77 | Restore animation queue code, callback bindings and the shared fallback. |
| `en.mob.boss.Queen.initDefensiveSkills` | equivalent | 66 | Keep defensive skill temporaries scoped to their original branches and reuse the interpolation fraction across all color channels. |
| `en.mob.boss.Queen.initOffensiveSkills` | equivalent | 50 | Preserve taunt reads, capture order and local lifetimes in the offensive skills. |
| `level.LootGen.generate` | equivalent | 11 | Restore loot paths, the typed name lookup and the item, tile and string lifetimes at switch joins. |
| `level.disp.Tumulus.decorateLevel` | equivalent | 5 | Recover the shared branch and scope mask, deck and layout temporaries around by-reference calls. |
| `pr.Level.update` | equivalent | 0 | Preserve the operand order in the bit test and the lifetime of the later reference argument. |
| `ui.NewItemDesc.onResize` | equivalent | 4 | Preserve reference lifetimes and string choices across item-name switches. Assign the icon in each branch. |

## Reproduce the full result

Use Linux, Python 3.12 with Crashlink dependencies and pytest, Haxe 4.0.5 with its matching std library and the project libraries. The HXML selects the OpenGL build with direct classpaths to the same castle, hscript and hlsteam directories. Use the Rust hlbc-score binary from the pinned revision. Locally the Cargo workspace was narrowed to avoid resolving unrelated GUI and other dependencies. The scorer sources and comparison rules are unchanged.

| Input | Revision |
|---|---|
| [Crashlink](https://github.com/N3rdL0rd/crashlink/tree/77d9436cf35496f0c8f081ef3d5599334ff96e83) | 77d9436cf35496f0c8f081ef3d5599334ff96e83 |
| [DeadCellsDecomp](https://github.com/N3rdL0rd/DeadCellsDecomp/tree/fc2711a8c91e204f9eec1992439b396a3c69ce0e) | fc2711a8c91e204f9eec1992439b396a3c69ce0e |
| [hlbc](https://github.com/N3rdL0rd/hlbc/tree/e27ec0d0951e9ddee3bc4088cd3d2eef5144ee3f) | e27ec0d0951e9ddee3bc4088cd3d2eef5144ee3f |
| Original hlboot.dat SHA-256 | 59350cad475a2375b9e39d7cd13fdb6e4ed9a027fd827ae5140f913c1c07ce7e |

Run in the extracted directory, with sibling checkouts and original image. On a clean Crashlink checkout use the combined patch. On a checkout with the previous 20,390-pass slots bundle already applied, change PATCH to the incremental patch. Apply only one. Use fresh output paths. Preserve the baseline for additional testing.

```bash
set -eu
KIT="$PWD"
CR="$(realpath ../crashlink)"
DC="$(realpath ../DeadCellsDecomp)"
REF="$(realpath ../hlboot.dat)"
export PYTHONDONTWRITEBYTECODE=1
export PYTHONPATH="$CR:$DC/tools${PYTHONPATH:+:$PYTHONPATH}"
export HLBC_SCORE="$(realpath ../hlbc/target/release/hlbc-score)"
sha256sum --quiet -c SHA256SUMS
PATCH="$KIT/crashlink-combined.patch"
# PATCH="$KIT/crashlink-skills.patch"
git -C "$CR" apply --check --whitespace=error "$PATCH"
git -C "$CR" apply "$PATCH"
(cd "$CR" && bash "$KIT/test-selection.sh")
(cd "$DC/deadcells" && mkdir -p bin && haxe "$KIT/recovery.hxml")
bash benchmark.sh "$DC/deadcells" "$REF" "$DC/recovered"
```

The default run compares all 20,404 verdicts against the stored prior inventory, checks the scores and instruction counts for unchanged methods, enforces the expected gains and independently checks the archived strict signatures. For an additional live comparison of the equivalence metadata, replace the last line with the block below. A retained compiled previous tree can be reused as the fourth argument.

```bash
python fast_replay.py "$DC/deadcells" "$REF" "$DC/recovery-base" --previous-only
(cd "$DC/recovery-base" && haxe "$KIT/recovery.hxml")
bash benchmark.sh "$DC/deadcells" "$REF" "$DC/recovered" "$DC/recovery-base"
```

The final output is in `recovered/bin`. The original image hash is enforced. The source and binary hashes are in `selection.json` and `summary.json`.

## Discover candidates independently

Use the compiled previous tree from the optional block above. Keep plans local because they contain generated Haxe method definitions.

```bash
python discover.py "$DC/recovery-base" "$REF" "$DC/plan.json"
python screen_batch.py "$DC/recovery-base" "$REF" "$DC/screen" "$DC/plan.json" --isolate
python summarize_screen.py "$DC/plan.json" "$DC/screen/bin/screen-0.json" "$DC/trial.csv" --check
python audit_sources.py "$DC/recovery-base" "$DC/recovered" --plan "$DC/plan.json"
```


## Reading the results

Run `python review_results.py` for a quick consistency check of the saved results. Pass the path to a fresh `bin/score.json` to check the verdict, score and instruction counts of every method. The full benchmark above recompiles the project, compares both bytecode images and verifies the nested signatures.

All 14 outstanding functions passed the full comparison. Start with `coverage-14.csv` for this stage, `cumulative-538.csv` for the original set and `verdicts.csv` for the entire measured inventory. `summary.json` records the tool versions, hashes and result counts. Earlier bundles under `previous/` preserve the history, including experimental candidates that failed at those stages.
