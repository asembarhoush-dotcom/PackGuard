# Stage 2 v7: standalone test and check against the v3, v5 and v6 flaws (2026-11-28)

## What was run

Stage 2 v7 (`packguard_v7_int8.onnx`, SHA-256 `ae1a5dc4380e2e671bda44644e9e61f688319d8fa8966c1d3e758152c9e774fc`, shipped threshold 0.50, 25-feature MIL aggregator on) scored every package directly, with no Stage 1 gate, on the same 3-vCPU Debian server and the same sets as the v3, v5 and v6 tests:

| Set | Packages |
|---|---|
| `known` (malicious) | 11,050 |
| `new` (malicious) | 9,085 |
| `benign` (v7 benign references) | 2,549 |

- The model was installed with `install_model.sh`; the archive checksum (`f3e2881a…`) and the ONNX checksum match `MODEL_DOWNLOAD.md`. The bundled `best_threshold.json` has the same content as the one in the repository. `stage2_filter.py --self-test` passes 14/14.
- Packages were read with v7's own `package_dir_to_record()` and `build_package_windows_with_meta()`, and scored one at a time with 3 ONNX threads through the shipped network and `score_package_with_mil_weights()`, so the latency is per package. The highest single-window probability (`raw_max`) was recorded next to the package probability.
- v3 figures are its full-set run (`~/pg-test-sets/stage2/`), v5 figures its stratified sample (30 per category and 500 benign, `~/pg-test-sets/diag5/`), v6 figures its full-set run (`~/pg-test-sets/diag6/`). v7 was also read on the exact v5 sample.
- Categories come from `test-sets/manifest_*.json`; 7 packages (4 `known`, 3 `new`) do not map to a category and are only in the totals.
- Harness: `flaw_check_v7.py score probes transforms hooks leak report`, the v6 harness adapted to v7's window builder and MIL aggregator, with a benign install-hook test and a code-shape leakage check added. Raw rows and summaries are in `~/pg-test-sets/diag7/` on the server.

Limits: this is Stage 2 alone, not the pipeline. The benign test set still has no install scripts (0 of 2,549), so benign hooks were tested by adding them to benign packages. Training was not rerun; training-side claims were checked in the code.

## Result

| | v3 (full sets, 0.62) | v5 (sample, 0.62) | v6 (full sets, 0.945) | **v7 (full sets, 0.50)** | v7 (full sets, 0.62) |
|---|---|---|---|---|---|
| `known` recall | 8,822/11,050 (79.8%) | — | 9,508/11,050 (86.0%) | **10,154/11,050 (91.9%)** | 9,947/11,050 (90.0%) |
| `new` recall | 7,696/9,085 (84.7%) | — | 7,786/9,085 (85.7%) | **8,440/9,085 (92.9%)** | 8,304/9,085 (91.4%) |
| All malicious | 16,518/20,135 (82.0%) | 1,267/1,350 (93.9%) | 17,294/20,135 (85.9%) | **18,594/20,135 (92.3%)** | 18,251/20,135 (90.6%) |
| **Benign flagged** | 390/2,549 (15.3%) | 140/500 (28.0%) | 87/2,549 (3.41%) | **29/2,549 (1.14%)** | 16/2,549 (0.63%) |
| AUC | 0.886 (final score) | 0.27–0.39 (network) | 0.978 | **0.991** | 0.991 |
| Median latency per package | 844 ms | 5 ms | 69 ms | **171 ms** | 171 ms |

On the exact v5 sample (1,350 malicious, 500 benign):

| | Malicious flagged | Benign flagged |
|---|---|---|
| v5 at 0.62 | 1,267 (93.9%) | 140 (28.0%) |
| v6 at 0.945 | 1,165 (86.3%) | 18 (3.6%) |
| v7 at 0.50 | 1,260 (93.3%) | 8 (1.6%) |
| v7 at 0.62 | 1,241 (91.9%) | 3 (0.6%) |

The published v7 figures reproduce: AUC 0.99137 (README 0.99131), 29 benign flagged at 0.50 (README 28), `known` 10,154 (README 10,150) and `new` 8,440 (README 8,440). The threshold sweep matches the README within 2 packages at every point.

### Operating points (all 22,684 packages)

| Threshold | Benign flagged | Recall (all) | `known` | `new` | Precision |
|---|---|---|---|---|---|
| 0.30 | 66 (2.59%) | 95.2% | 94.8% | 95.8% | 99.66% |
| 0.40 | 48 (1.88%) | 93.4% | 92.8% | 94.0% | 99.75% |
| **0.50** | **29 (1.14%)** | **92.3%** | **91.9%** | **92.9%** | **99.84%** |
| 0.62 | 16 (0.63%) | 90.6% | 90.0% | 91.4% | 99.91% |
| 0.70 | 12 (0.47%) | 88.4% | 89.1% | 87.5% | 99.93% |
| 0.80 | 7 (0.27%) | 82.1% | 79.3% | 85.4% | 99.96% |
| 0.90 | 5 (0.20%) | 69.6% | 64.9% | 75.2% | 99.96% |
| 0.945 | 2 (0.08%) | 57.3% | 51.7% | 64.2% | 99.98% |

| Benign false-alarm rate | v6 recall | v7 recall |
|---|---|---|
| 1.0% | 75.5% | 92.2% |
| 2.2% | 82.3% | 93.6% |
| 2.4% | 83.3% | 94.3% |
| 5.0% | 88.8% | 97.2% |

### Benign false alarms at 0.50

The 29 benign packages flagged, highest first: `decode-jwt` (0.960), `controversial_kangaroo_pink-66` (0.958), `enhanced-word-mcp-server` (0.936), `shell-history` (0.922), `your-installer-package` (0.922), `northern_albatross_amethyst-33` (0.858), `subordinate` (0.816), `dev-ip` (0.789), `express-winston` (0.785), `launch-pack-core` (0.744), `systeminformation` (0.732), `spec-lite` (0.703), `@vscode/sudo-prompt` (0.691), `neko-database` (0.674), `pigpio-client` (0.649), `hawk` (0.637), `mitem` (0.620), `emoji-cz` (0.586), `temp-mail-io` (0.584), `fs-extended-attributes` (0.580), `ethereumjs-util` (0.579), `log4js` (0.575), `@hapi/hapi` (0.570), `publish-please` (0.528), `js-calendar-converter` (0.521), `@tailwindcss/line-clamp` (0.516), `downloadjs` (0.514), `joytpl` (0.512) and `@fingerprintjs/fingerprintjs` (0.501).

## Results per category

Lowest v7 recall first. v5 is out of 30 per category.

| Set | Category | Packages | v3 | v5 | v6 at 0.945 | **v7 at 0.50** | v7 at 0.62 | v7 − v6 |
|---|---|---|---|---|---|---|---|---|
| known | `T3_padding` | 530 | 71.3% | 23/30 | 100.0% | **50.9%** | 40.9% | −49.1 |
| new | `stream_clone` | 300 | 0.0% | 30/30 | 38.0% | **55.0%** | 46.3% | +17.0 |
| new | `mal_encoded` | 400 | 93.5% | 26/30 | 96.2% | **66.5%** | 57.3% | −29.7 |
| new | `mal_shape` | 284 | 95.1% | 29/30 | 85.9% | **76.1%** | 71.1% | −9.8 |
| known | `T1_format` | 530 | 77.7% | 26/30 | 74.5% | **77.4%** | 73.2% | +2.9 |
| new | `mal_scripts` | 299 | 93.3% | 27/30 | 86.3% | **78.9%** | 76.9% | −7.4 |
| known | `mal_newver` | 498 | 90.4% | 27/30 | 85.7% | **79.1%** | 73.9% | −6.6 |
| new | `mal_stream` | 899 | 91.2% | 30/30 | 84.4% | **81.3%** | 78.5% | −3.1 |
| known | `mal_known` | 722 | 82.7% | 24/30 | 84.1% | **84.5%** | 81.3% | +0.4 |
| known | `mal_scripts` | 479 | 96.2% | 29/30 | 89.4% | **87.7%** | 87.7% | −1.7 |
| new | `dns_beacon` | 300 | 100.0% | 30/30 | 100.0% | **89.7%** | 86.0% | −10.3 |
| new | `env_dump` | 300 | 100.0% | 30/30 | 70.7% | **90.3%** | 87.3% | +19.6 |
| known | `mal_newname` | 2,497 | 82.9% | 24/30 | 88.3% | **91.7%** | 88.5% | +3.4 |
| known | `T2_rename` | 530 | 68.9% | 23/30 | 48.5% | **94.0%** | 93.2% | +45.5 |
| new | `webhook_exec` | 300 | 100.0% | 30/30 | 100.0% | **94.3%** | 91.7% | −5.7 |
| known | `payload_base64` | 265 | 3.8% | 27/30 | 96.6% | **99.6%** | 99.6% | +3.0 |
| known | `encoded_loader` | 600 | 46.7% | 0/30 | 1.2% | **100.0%** | 100.0% | +98.8 |
| new | `split_payload` | 300 | 89.7% | 30/30 | 5.3% | **100.0%** | 100.0% | +94.7 |
| new | `eval_decode` | 300 | 26.7% | 30/30 | 19.3% | **100.0%** | 100.0% | +80.7 |
| new | `crypto_miner` | 300 | 100.0% | 30/30 | 64.7% | **100.0%** | 100.0% | +35.3 |
| new | `env_exec_net` | 300 | 100.0% | 30/30 | 81.7% | **100.0%** | 100.0% | +18.3 |
| new | `obfuscated` | 300 | 61.0% | 30/30 | 86.7% | **100.0%** | 100.0% | +13.3 |
| new | `telegram_bot` | 300 | 100.0% | 30/30 | 90.0% | **100.0%** | 100.0% | +10.0 |
| new | `script_net_encoding` | 300 | 90.0% | 30/30 | 94.3% | **100.0%** | 100.0% | +5.7 |
| new | `obfuscated_loader` | 300 | 16.0% | 30/30 | 95.3% | **100.0%** | 100.0% | +4.7 |
| known | `multi_stage` | 600 | 99.5% | 30/30 | 99.5% | **100.0%** | 100.0% | +0.5 |
| new | `reverse_shell` | 300 | 100.0% | 30/30 | 99.7% | **100.0%** | 100.0% | +0.3 |
| known | `T4_base64` | 530 | 70.2% | 27/30 | 100.0% | **100.0%** | 100.0% | 0 |
| known | `padded_loader` | 600 | 52.2% | 30/30 | 100.0% | **100.0%** | 100.0% | 0 |
| known | `payload_hex` | 265 | 42.3% | 25/30 | 100.0% | **100.0%** | 100.0% | 0 |
| new | `credential_harvest` | 300 | 0.0% | 30/30 | 100.0% | **100.0%** | 100.0% | 0 |
| | 14 more categories | 5,400 | 100.0% | 30/30 | 100.0% | **100.0%** | 100.0% | 0 |

The 14 categories at 100% in v3, v6 and v7 are `dropper`, `install_scripts`, `stealer` and `typosquat` (`known`), and `discord_webhook`, `hex_loader`, `net_host`, `net_sensitive`, `wallet_stealer`, `script_dependency_confusion`, `script_env_exfil`, `script_net_host`, `script_net_sensitive` and `script_reverse_shell` (`new`). `dns_beacon` and `webhook_exec` were also in that group for v6 and now miss 10.3% and 5.7%.

`T2_rename` at 94.0% and `T4_base64` at 100% do not show that v7 recognises those families; see new flaw 1.

## v3 flaws

| # | v3 flaw | v7 code | v7 measured | Status |
|---|---|---|---|---|
| 1 | Rule layer overrides the network and causes most false alarms | No override. The package score comes from a small learned MIL network over 25 features; 9 of them are regex source/sink flags (`metrics_v7.py`), fed in with learned weights, never as a verdict. | Benign flagged 15.3% → 3.41% (v6) → **1.14%**. Benign packages with `exec`/`spawn`/`child_process`: v3 196/381, v6 26/381, **v7 15/381 (3.9%)**. With `axios`/`fetch(`/`discord`/`telegram`/`webhook`: 91/144 → 7 → **3/144 (2.1%)**. "Trojan" words: 5/10 → 0 → **0/10**. `git rev-parse`: 5/5 → 0 → **0/5**. | **Fixed** |
| 2 | Rules hide real malware and are easy to evade | No caps or allowlist | The three v3 evasion packages are caught (0.961, 0.991, 0.993). `credential_harvest` 100%, `payload_base64` 99.6%. `stream_clone` 0% (v3) → 38.0% (v6) → **55.0%**. | **Mostly fixed** (`stream_clone` still 45% missed) |
| 3 | Module names guessed from their length | No length heuristic | — | **Fixed** |
| 4 | The network sees less than half of a normal package | Up to 12 windows of 2,300 characters, up to 24 files read, windows built from the first 18 | Benign code seen (character estimate): mean 47% (v3) → 59% (v6) → **53.8%** (median 56%). **2,264/2,549 (88.8%)** benign packages not fully seen (v6 80.5%). 2,010 (78.9%) have at least one window cut at 512 tokens, 511 (20%) hit the 12-window cap and 302 have more than 18 code files. Benign flagged when cut 28/2,264 (1.2%), when it fits 1/285 (0.35%). Malware recall when cut 84.4%, when it fits 96.2%; v6 was 89.8% and 84.2%. | **Not fixed** (coverage lower than v6; the cut/fit gap now hurts recall) |
| 5 | The network alone cannot reach a low false-alarm rate | Network + MIL aggregator | Recall at 1% false alarms 92.2%, at 2.4% 94.3%, at 5% 97.2% (v6: 75.5%, 83.3%, 88.8%). Stage 1 v6 is 94–98% at 2.2% on T1–T4. | **Fixed** |
| 6 | Validation leaks; published numbers are optimistic | Guard now blocks the `package` and `base` names from both test manifests and every held-out fingerprint | Rerunning v7's guard on the combined corpus: 2,986 of 8,433 packages are eligible for training. No T1–T4 or payload source package passes by name (v6: 307/530 of each T1–T4 tier). By code shape, 13/526 of each T1–T4 tier's source shapes and 7/264 of each payload tier's are still in the eligible pool, and 138 of the 2,672 test code shapes overall (146 pool packages). The held-out set also steered decisions again (v6 new flaw 3). | **Mostly fixed** (code shape not guarded; test set used for tuning) |
| 7 | Training and inference input built differently | One `record_builder.py` for training, evaluation and inference | — | **Fixed** (malware training windows are still the top 1–2 per package by keyword density, while benign packages keep up to 7) |
| 8 | Speed: 16.5 ms claimed, 844 ms measured | 6-layer 768-dim student (39.4 MB INT8), up to 12 windows per package | Median **171 ms**, mean 404 ms, p95 1,728 ms, max 4.9 s per package; **benign median 875 ms**. 2.5 hours for all 22,684 packages (v6: 61.5 minutes, median 69 ms). The README states a 76.7 ms median on 4 threads for a 500-package sample: 2.2× below this test. | **Regressed vs v6; claim not reproduced** |

## v5 flaws

| # | v5 flaw | v7 code | v7 measured | Status |
|---|---|---|---|---|
| 1 | The network does not separate benign from malicious (AUC 0.27–0.39) | Teacher, KL-LoRA, student and MIL aggregator retrained | AUC 0.991 on all 22,684 packages, 0.994 on the exact v5 sample. Median probability: benign 0.003, malicious 0.963. Highest window alone: AUC 0.990. | **Fixed** |
| 1a | Wrong tokenizer at inference | `tokenizers` loads `tokenizer.json`; no hash fallback | Self-test 14/14 | **Fixed** |
| 1b | Distillation broken: unshuffled corpus, silent fallbacks, no student evaluation | Fails loudly on a small or unbalanced dataset; teacher AUC gate 0.94; ONNX AUC gate 0.965 on `dev_val` | Not rerun | **Fixed in code** |
| 2 | A regex classifier with fixed scores | No fast path | 16,646 distinct scores. The most common (0.964442, 0.98666, 0.981955, 0.86279) each occur on exactly 300 packages: generated categories whose 300 fixtures are near-identical, not constants. | **Fixed** |
| 3 | `is_v5_false_alarm_benign()` causes almost every miss | Removed | The categories it hid are now caught: `encoded_loader` 100%, `split_payload` 100%, `eval_decode` 100%. | **Fixed** |
| 4 | Positive rules flag ordinary code | No rules | `git rev-parse` helper 0.006. Benign packages with a `.me`/`.is`/`.pro`/`.link`/`.to`/`.shop`/`.work`/`.cn`/`.ru` URL: 0/16 flagged; with `while (true)`: 0/73. | **Fixed** |
| 5 | Published numbers | SHA-256 published and checked by the installer; `--self-test` | Checksums match; self-test 14/14; recall, false alarms, AUC and the sweep reproduce. Latency does not, and "zero overlap" holds for names and fingerprints but not for code shape (v3 flaw 6). | **Mostly fixed** |

## v6 flaws

| # | v6 flaw | v7 measured | Status |
|---|---|---|---|
| 1 | Benchmark transforms detected by their shape, not by the family | The padding shortcut is gone, but renaming and the `eval(base64)` wrapper still are shortcuts, and renaming got much worse. See new flaw 1. | **Partly fixed** |
| 2 | Recall regressed on several new-campaign categories | All six v6 regressions are fixed: `split_payload` 5.3% → 100%, `crypto_miner` 64.7% → 100%, `env_dump` 70.7% → 90.3%, `env_exec_net` 81.7% → 100%, `telegram_bot` 90.0% → 100%, `T2_rename` 48.5% → 94.0%. New regressions: `T3_padding` −49.1, `mal_encoded` −29.7, `dns_beacon` −10.3, `mal_shape` −9.8, `mal_scripts` (`new`) −7.4, `mal_newver` −6.6, `webhook_exec` −5.7. See new flaw 2. | **Fixed, with new regressions** |
| 3 | The held-out set was used to steer the model | Repeated. See new flaw 3. | **Not fixed** |
| 4 | Install hooks untested on benign code | 14 common benign hooks on a small benign file: 13 score 0.0007–0.010; `opencollective-postinstall` scores **0.779 (flagged)**. Adding a random benign hook (`postinstall`/`install`/`preinstall`/`prepare`) to each of the 500 benign sample packages: 3 flagged against 8 without (median 0.0019 against 0.0030). The benign test set still has no real `package.json` hooks. | **Mostly fixed** (one false alarm; real hooked benign set still missing) |

## New flaws found in v7

### 1. Renaming and the `eval(base64)` wrapper are still detected by their shape

The 500 benign packages of the v5 sample were transformed the way the test generator transforms malware, and T1/T3 malware was scored with the transform undone.

| Benign sample (500) | v6 flagged (0.945) | **v7 flagged (0.50)** | v7 median probability |
|---|---|---|---|
| Unchanged | 18 (3.6%) | **8 (1.6%)** | 0.003 |
| T1: `/* reformatted */` + indent | 16 (3.2%) | **5 (1.0%)** | 0.003 |
| T1: indent only | 19 (3.8%) | **5 (1.0%)** | 0.003 |
| T2: identifiers, strings, numbers renamed | 89 (17.8%) | **367 (73.4%)** | 0.744 |
| T3: 320 `_pg_pad_N` functions on each side | 500 (100%) | **5 (1.0%)** | 0.046 |
| T3 without the `/* padded */` line | 500 (100%) | **7 (1.4%)** | 0.045 |
| T3 shape with neutral function names | 314 (62.8%) | **1 (0.2%)** | 0.009 |
| 10 `_pg_pad_N` functions in front | 71 (14.2%) | **8 (1.6%)** | 0.005 |
| 1 `_pg_pad_N` function in front | 25 (5.0%) | **8 (1.6%)** | 0.003 |
| T4: whole file behind `eval(Buffer.from(…,"base64"))` | 476 (95.2%) | **496 (99.2%)** | 0.908 |
| Identifiers renamed to `_0x…` names | 226 (45.2%) | **268 (53.6%)** | 0.519 |

| Malware | As shipped | Transform undone |
|---|---|---|
| `T1_format` (530) | 410 (77.4%) | marker removed: 437 (82.5%) |
| `T3_padding` (530) | 270 (50.9%) | marker removed: 287 (54.2%); marker and padding removed: 435 (82.1%) |

- **Renaming is the new shortcut.** Benign code with T2 renaming is flagged 73.4% of the time, four times v6's rate. That explains the `T2_rename` jump from 48.5% to 94.0%: the network has learned the shape of `v0`, `v1`, … identifiers and random strings. `prepare_v7_dataset.py` applies its own `transform_t2_rename_identifiers()` to both classes, but it renames at most 48 declared local names and leaves strings, numbers and other identifiers alone. The test generator renames every non-keyword identifier and randomises every string and number, so the benign side never saw that shape.
- **The `eval(base64)` wrapper flags benign code 99.2% of the time.** `T4_base64` at 100% measures the wrapper, not the hidden family. The benign training transforms include data-only base64 (`DATA_B64` decoded with `JSON.parse`) but no `eval` wrapper.
- **`_0x` identifiers flag 53.6% of benign packages** (v6 45.2%). The benign training transforms include terser but not `javascript-obfuscator`, which is applied to malware only. `@fingerprintjs/fingerprintjs@5.3.0`, which ships obfuscated code, is still a benign false alarm.
- **Padding no longer flags benign code, but it now hides malware.** v6's `_pg_pad_` shortcut is gone (100% → 1.0%). But `T3_padding` malware drops from 82.1% without padding to 50.9% with it: 320 dead functions on each side push the payload out of the windows the network reads. `padded_loader` stays at 100%; why its padding does not hide the payload the same way was not checked.
- **T1 shows no marker shortcut:** the comment changes nothing on benign code, and removing it raises malware recall by 5 points.

### 2. The MIL aggregator buys false alarms with recall

The highest single-window probability alone would flag 237 benign (9.3%) and 19,821 malicious (98.4%) packages at 0.50. The MIL aggregator brings that to 29 benign and 18,594 malicious: it removes 208 benign false alarms and 1,227 detections, and never raises a package above the threshold that a window had not already raised. The AUC barely moves (0.990 window-only, 0.991 MIL), so most of the false-alarm drop comes from recalibrating the threshold rather than from better separation.

The lost detections land in specific categories: `T3_padding` (−49.1 points vs v6), `mal_encoded` (−29.7), `dns_beacon` (−10.3), `mal_shape` (−9.8), `mal_scripts` (`new`, −7.4), `mal_newver` (−6.6) and `webhook_exec` (−5.7). The v7 README lists `T3_padding` and `mal_encoded` as remaining gaps; `dns_beacon`, `webhook_exec`, `mal_shape` and `mal_newver` are not mentioned. Five of the seven real DataDog categories lose recall (`mal_shape`, `mal_scripts` in both sets, `mal_newver`, `mal_stream`), and these are the categories closest to what a live scan sees.

### 3. The held-out set was used to steer the model again

- `lora_patch_v7.py` describes the "remaining benign false-alarm tail" it was written to close: `decode-jwt`, `launch-pack-core`, `axios`, `hawk` and `shell-history`. Four of these five (`decode-jwt@1.0.2`, `launch-pack-core@1.16.10`, `hawk@9.0.2`, `shell-history@2.0.1`) are packages in the 2,549-package held-out benign test set; `axios` is not in it.
- The same docstring targets "the recall regressions observed in v7 (`T3_padding`, `mal_encoded`)", which are held-out test categories, and the v7 README picks its "Transparent Remaining Gaps" from the held-out per-category results.
- The patch did not remove those four false alarms: they still score 0.960, 0.744, 0.637 and 0.922, all flagged at 0.50. But the 22,684 packages have now been consulted by two model versions; they are no longer an untouched test set. As v6 recommended, a v8 needs a fresh held-out set that no checkpoint or patch decision has looked at.

### 4. Coverage and speed both got worse

v7 sees less of a typical benign package than v6 (53.8% against 59%) and takes 2.5× longer per package (171 ms against 69 ms median; 875 ms against 305 ms for benign packages). Windows are still sized in characters (2,300), so 78.9% of benign packages have a window cut at 512 tokens, and the 12-window cap is hit by 20% of benign packages. The larger 768-dim student, up to 12 windows and the AST de-obfuscator on every file explain the time. The README latency (76.7 ms median, 4 threads, 500-package sample) does not reproduce one package at a time on 3 vCPUs.

## Suggested fixes, in order of expected effect

1. Make the benign transforms match the test generator: T2 renaming that also randomises strings and numbers, `javascript-obfuscator`, and `eval(base64)` wrappers applied to benign code. Report the transformed-benign false-alarm rate next to every T1–T4 figure.
2. Stop padding from hiding the payload: size windows in tokens, drop repeated dead blocks before windowing (as Stage 1 `-x 1` does), and make the density search find payloads between long runs of filler.
3. Recover the categories the MIL aggregator gave up (`mal_encoded`, `dns_beacon`, `mal_shape`, `mal_newver`, `webhook_exec`) on a validation split, not on the held-out set, and report window-only and MIL results side by side.
4. Freeze a fresh held-out set that no version has seen, extend the leakage guard to code shape (`base_group` and `group`), and stop naming held-out packages or categories in patch scripts and READMEs.
5. Add a benign set with real `package.json` lifecycle scripts and obfuscated or minified vendor code.
6. Report latency one package at a time on a stated CPU, next to the batched figure, and set a per-package budget before enlarging the student again.
