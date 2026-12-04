# Gemma 4 developer-agent campaign record

This is a publication-shaped, source-mapped record of the Gemma 4 31B developer-agent tuning campaign, with a separate account of the December 2 serve-shaped v8 run. It preserves the negative nine-task result, the training-data terminal-action gap, a mixed four-task screen, and evidence gaps that prevent stronger claims.

## Bottom line

- The untuned 31B base resolved 4/9 verified tasks; checkpoints at steps 50, 100, 150, and 190 resolved 3/9, 2/9, 1/9, and 1/9 on that same debugging instrument.
- The 1,896-row training file contained 22,798 calls to four tools and zero submit_patch calls; 1,891 episodes ended in assistant prose despite every prompt declaring submit_patch.
- The later v8 four-task curve was 1/4 → 2/4 → 1/4 → 1/4 → 2/4; a prompt-only guard also reached 2/4 on the same task pair, so this screen does not isolate a weight effect.
- Smoke7, E4B, unseen-task, final Kaggle pending-duration, and dollar-cost claims are marked unverified or not measured where primary records were unavailable.
- RunPod was emptied completely: zero pods, zero network volumes, $0.0000/hr spend, $56.31 balance. Three unreadable storages were deleted on the owner's decision rather than kept for $0.071/hr; their contents are unrecoverable and no reported number depends on them. The Spark `lora-multi` container was stopped and retained; no Gemma process matched, GPU utilization was 0%, and memory use was 10.5 GB of 124.6 GB. See §12.

## Artifacts

- main.md — full paper, including methods, results, limitations, and reproduction notes.
- tables/ — standalone result, data, instrument-status, cost, and Drive archive index tables.
- figures/ — SVG versions of the nine-task curve, four-task screen, training tool-call counts, and cost evidence ledger.
- ../SOURCES.md — claim-to-evidence map and explicit missing-source register.

## Durable locations

## Published site

The paper is on GitHub Pages at **https://nathanaelguitar.github.io/gemma4-paper/**, served from the
public repository `nathanaelguitar/gemma4-paper` (branch `main`, root). Pages could not be enabled on this
private repository on the current plan, so the published site lives in its own repository and holds only
the built site. `build-site.py` in this paper directory regenerates it.

- Paper repository: github.com/nathanaelguitar/gemma4-developer-agent, branch paper/campaign-record-20261202; the paper and source map are committed there.
- Drive paper copy: gdrive:gemma4-paper-20261202/.
- v8 adapter archive: gdrive:gemma4-adapters/2026-12-02-v8/; checkpoints, logs, bundle, hashes, and archive manifest.
- v8 source and screen records: ~/build-tmp/gemma4-evidence-20261202/campaign/adapters/v8-serve-shaped-step10-20261202/.
- Nine-task records and data audit: ~/build-tmp/gemma4-evidence-20261202/research/r2e/ plus Spark ~/gemma4-status/WHY-TRAINING-SUBTRACTS-20261128.md.
- Large raw training file: Spark ~/gemma4/qlora-r2e/artifacts/processed_v2_servedprompt_17472/train.json; it is 74 MB, remains on Spark, and is identified by SHA-256 in SOURCES.md.
- Campaign status snapshot: ~/build-tmp/gemma4-status-artifact-20261202/campaign-status-20261202.html.
