# When tool-use supervision subtracts capability

**A source-mapped record of the Gemma 4 31B developer-agent tuning campaign submitted to
[Google – The Gemma 4 Developer Agent Competition](https://www.kaggle.com/competitions/gemma-4-developer-agent) on Kaggle.**

**Nathanael Gill** · Canopy AI
[Portfolio](https://nathanaelguitar.github.io/) ·
[LinkedIn](https://www.linkedin.com/in/nathanaelgill/) ·
[GitHub](https://github.com/nathanaelguitar)

Read the paper: **https://nathanaelguitar.github.io/gemma4-paper/**

---

## Abstract

This report records a small developer-agent tuning campaign around the 31B Gemma 4 instruction
model, run against a nine-task debugging instrument with patch-bound verification. The untuned base
resolved 4/9 tasks; four QLoRA checkpoints resolved 3/9, 2/9, 1/9, and 1/9 at steps 50, 100, 150, and
190, and each later solved set was a subset of the earlier one. No adapter solved a task the base did
not solve. An audit of the training snapshot found the likely mechanism: 1,896 demonstrations
contained 22,798 calls to four file and command tools and zero `submit_patch` calls, even though every
system prompt declared that tool. A separate serve-shaped run produced a mixed four-task screen that a
prompt-only guard matched, so it does not isolate a weight effect.

The practical result is negative and useful: the 190-step run did not improve the measured debugging
suite, and the training-data mechanism behind that is identifiable and repairable in principle.

## What is here

| Path | What it holds |
|---|---|
| `main.md` | The full paper: methods, results, limitations, reproduction notes, shutdown record. |
| `tables/` | Standalone result, data, instrument-status, cost, and archive tables. |
| `figures/` | SVG versions of the nine-task curve, four-task screen, training tool-call counts, and cost ledger. |
| `../SOURCES.md` | Claim-to-evidence map (S01–S29) and the register of claims not promoted to findings. |
| `build-site.py` | Regenerates the published site from `main.md`, `tables/`, and `SOURCES.md`. |

## What the record refuses to claim

The paper is deliberately narrower than the campaign brief. It does not claim statistical ranking
between checkpoints on a nine-task instrument (exact paired McNemar, base against step 190, gives
p = 0.25), does not treat the four-task screen as a competition score, and marks smoke7, the E4B
panel, target dataset sizes, and dollar costs as unverified or not measured where primary records
were missing. The first-place solution's reported score came from an exploit of the scoring harness,
documented here as reported by other participants, not as a modelling result.

## Citation

> Gill, N. (2026). *When tool-use supervision subtracts capability: a record of Gemma 4
> developer-agent tuning.* Canopy AI. https://nathanaelguitar.github.io/gemma4-paper/
