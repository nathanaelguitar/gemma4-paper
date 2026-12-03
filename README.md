# When tool-use supervision subtracts capability

A source-mapped record of a Gemma 4 31B developer-agent tuning campaign that did not beat its base model.

**Read the paper:** https://nathanaelguitar.github.io/gemma4-paper/

| File | What it is |
|---|---|
| `index.html` | The full paper (12 sections, 4 figures) |
| `tables.html` | Six standalone tables: results, data counts, instrument status, cost evidence, archive index |
| `sources.html` | Claim-to-evidence map, S01–S26, and the register of unverified claims |
| `main.md` | Markdown source of the paper |
| `SOURCES.md` | Markdown source of the evidence map |

## What the record claims

- The untuned 31B base resolved 4/9 tasks on a nine-task debugging instrument; QLoRA checkpoints at steps 50, 100, 150, and 190 resolved 3/9, 2/9, 1/9, and 1/9. Later solved sets were strict subsets of earlier ones.
- The training snapshot contained 1,896 episodes and 22,798 calls to four tools, with **zero** `submit_patch` calls, though every system prompt declared that tool. 1,891 episodes ended in assistant prose.
- A later serve-shaped four-task screen gave base 1/4 and checkpoints 2/4, 1/4, 1/4, 2/4. A prompt-only guard also reached 2/4 on the same solved pair, so the screen does not isolate a weight effect.

## What it does not claim

No realized dollar cost is measured for any run. Smoke7, the E4B panel, target dataset sizes, and the final competition pending duration are marked unverified or not measured. The three deleted RunPod storages were never inventoried, and their contents are unrecoverable.

Separate lineage: the source tree lives in the private `gemma4-developer-agent` repository, branch `paper/campaign-record-20261202`. This repository holds only the published site.
