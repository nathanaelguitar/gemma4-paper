# When tool-use supervision subtracts capability: a record of Gemma 4 developer-agent tuning

Campaign record · evidence cutoff 2026-12-02

## Abstract

This report records a small developer-agent tuning campaign around the 31B Gemma 4 instruction model. The primary comparison used a nine-task debugging instrument with patch-bound verification. The untuned base resolved 4/9 tasks. Four QLoRA checkpoints resolved 3/9, 2/9, 1/9, and 1/9 at steps 50, 100, 150, and 190. Each later solved set was a subset of the earlier one. No adapter solved a task the base did not solve. The sample is too small to rank checkpoints statistically; an exact paired McNemar comparison of base against step 190 gives p = 0.25.

An audit of the training snapshot found a sharp target-action omission: 1,896 demonstrations contained 22,798 calls to four file and command tools, but no submit_patch call, even though every system prompt declared that tool. Of the episodes, 1,891 ended with assistant prose rather than a tool call. Evaluation traces also showed that adapters reached submit_patch less often than the base and more often died at the context boundary. This is a plausible mechanism for capability loss, not an isolated causal experiment.

A separate, serve-shaped 31B run produced mixed results on a four-task screen: base 1/4; checkpoint steps 10, 20, 30, and 40 recorded 2/4, 1/4, 1/4, and 2/4. Step 40 therefore breaks any claim that the later curve was monotonically worse. A four-line prompt guard also raised the base to 2/4 on the same four tasks, resolving the same pair as step 10. Four additional tasks were summarized as a tie, 2/4 versus 2/4, but their raw records were not present in the retained evidence tree. None of these small screens is a competition score or a forecast.

The practical result is negative and useful: the 190-step run did not improve the measured debugging suite, the likely training-data mechanism is identifiable and repairable in principle, and the later small screen does not isolate adapter effects from prompt effects. Several campaign claims, including smoke7, an E4B panel, the final Kaggle pending duration, target dataset sizes, and dollar costs, remain unverified or not measured.

## 1. Introduction and problem

The task was to determine whether supervised fine-tuning could improve a repository-editing agent based on Gemma 4 31B. The agent receives an issue, explores a checked-out repository through tools, edits files, runs tests, and must explicitly submit a patch. The evaluator scores a task only when the captured patch passes the task’s reference verification suite. A useful adapter therefore has to preserve code reasoning and tool discipline while reliably reaching the terminal submission action.

The campaign began with a measured structural failure in tool calls and a set of corrective and training hypotheses. Work included data preparation, adapter training, fixed task screens, harness and packaging audits, and competition submissions. This paper is a record of that work, not a new experiment. It treats retained task-level records and committed analysis as distinct evidence classes. Aggregate numbers from a summary are not promoted to primary observations when raw task records are missing.

Three questions organize the record. First, did the 31B QLoRA checkpoints improve verified repository-task resolution? Second, what in the supervised corpus and serving path could explain a decline in termination and submission behavior? Third, what does the later serve-shaped run establish beyond the earlier negative result? The evidence answers the first question negatively for the nine-task instrument. It identifies a clear gap in terminal-action supervision for the second, while leaving attribution open. The third remains an underpowered screen with mixed checkpoint and prompt-only results.

The evidence supports a narrower conclusion than “fine-tuning is harmful” or “more training is worse.” It supports that this one data/recipe/checkpoint series did not beat base on nine selected debugging tasks; the recorded solved sets are nested; and task completion behavior changed alongside score. A small four-task screen later shows a local step-10/step-40 gain which cannot be attributed to weight updates alone because a prompt guard attains the same score and same solved-task pair.

## 2. Competition and evaluation regime

The setting was **Google – The Gemma 4 Developer Agent Competition**, a Kaggle-hosted, Google DeepMind
sponsored hackathon run from 2026-09-23 to 2026-12-02, with an entry and team-merger deadline of
2026-11-25 and a final submission deadline of 2026-12-02 23:59 UTC. It offered $65,000 across three
places ($37,000, $18,000, $10,000), with a separate $35,000 paper track. [S29]

The competition harness evaluates repository tasks by applying the agent’s captured patch and running task-specific verification. The retained harness documentation describes 129 tasks in the evaluation set, an official compaction threshold of 14,336 tokens, compaction interval 15, overlap 2, retention size 5, and default evaluation limits of 60 minutes, 100 tool calls, and 500 turns. It separately records command and verification limits of 300 seconds. These are local harness documentation values, not a live API response. The brief’s 3,000-second-per-task figure was not found in the primary contract files inspected; it should not be repeated as verified. [S01, S02]

The nine-task debugging instrument was deliberately smaller and used different limits: 20 minutes per task, 32,768 context tokens, 4,096 output tokens, 45 tool calls, 60 turns, 60-second commands, 300-second verification, and concurrency two. Its retained protocol does not document the official 14,336-token compaction configuration, so comparability on compaction behavior is not established; its time limit also differed from the harness’s documented 60-minute default. [S01, S03]

The later four-task serve-shaped screen was labeled official in run metadata and used the frozen official prompt and split. However, the retained task configuration set five minutes per task, 45 calls, 60 turns, 60-second commands, and 300-second verification. The official token threshold was 14,336, but no episode in the screen record is shown to have crossed it. This screen was therefore closer to the serving and prompt path than the nine-task series, but it did not reproduce the full task budget in the retained harness documentation. [S04, S05]

The exact evaluation setting for the reported smoke7 and E4B panel claims could not be reconstructed from retained task-level configuration and records. The Kaggle competition score is a separate measure: a December 2 dashboard snapshot recorded an earlier trained adapter and the untuned base both at 0.12, while the final daily slot was used by submission 59254452, described in that snapshot as base weights plus a guard prompt and no adapter. The snapshot did not report that submission’s score; the competition API later returned 0.08 public and 0.12 private for it, against a team score of 0.13 (Section 13). The claimed pending interval at close and the claimed 403 competitions.participate response do not appear in a primary API record reviewed for this report. [S06, S27]

## 3. Data: construction, action coverage, and size targets

The principal training snapshot was named processed_v2_servedprompt_17472. The Spark copy was read in place; the 74 MB training JSON was not copied to this machine. Its SHA-256, computed on Spark, was 35ff83b97e0a0818ae8247b3356c117e186feea48505d5e0b10a7a6b60a6101d. The training snapshot contains 1,896 rows and 17,472-token rendering capacity; its longest measured row is 17,410 tokens. The local corpus accounting traces the data to 3,231 source trajectories, with 2,092 retained rows pooled across training and validation, split into 1,896 training and 196 validation rows. The row-selection and length-cap discussion is in the R2E-Gym data documentation. [S07, S08]

This corpus is not small in tool activity. A read-only pass over the raw training file on Spark counted 22,798 calls: 10,713 run_command, 5,405 read_file, 4,585 edit_file, and 2,095 write_file. There were zero submit_patch calls. Every one of the 1,896 system prompts declared submit_patch, and 1,891 episodes ended with assistant prose rather than a tool call. The missing action was not merely underrepresented; it was absent from the supervised tool-call targets in this file. The dataset SHA above and the remote path are retained in SOURCES.md so the audit can be repeated without transferring the dataset. [S07, S09]

The source-data mapping explains the omission. The dataset card records the finish policy as “as-final-text”: a source trajectory’s terminal finish was rendered as assistant prose. The remapper also has an emit-submit-patch policy that produces a synthetic terminal call, but the campaign used the default prose policy. That establishes how the gap arose in the data pipeline. It does not prove that adding synthetic submit_patch examples would raise task resolution; the post-action observation would still differ from the live harness’s patch receipt. [S09]

The same snapshot contains substantial edit supervision: 4,585 edit_file calls, including 4,358 with at least one real newline in a string argument. The served-prompt audit counted 8,600 newline-bearing edit values, 8,579 of them with a real newline and only 21 with escaped-newline characters alone. Another audit found that the closing delimiter after multiline values is supervised at 8,579 of 8,579 such training positions. These data show that multiline edits were represented and labeled; they do not show that a one-epoch adapter learned to emit a structural delimiter reliably at long context. The evidence locates the scarcity more clearly at the terminal action and the training/serving convention boundary than at the mere presence of multiline edit examples. [S10, S11]

The brief names dataset-size targets of 100, 300, and 1,000 episodes. No retained artifact reviewed here demonstrates controlled runs at those sizes or reports their task scores. They are treated as design targets only; results for each size are not measured. The corpus numbers above describe the 1,896-row training snapshot and should not be substituted for those size-target experiments. [S08, S12]

## 4. Training

### 4.1 31B checkpoint series

The nine-task checkpoints came from a QLoRA series on Gemma 4 31B. The retained training analysis records learning rate 1e-4, one epoch, 237 planned optimizer steps, LoRA rank 16, alpha 32, dropout 0.05, effective batch size 8, cosine schedule with seven warmup steps, bfloat16, and paged AdamW 8-bit. The observed comparison stops at step 190. The source analysis reports that step 50 was about 0.21 epoch, so the regression was already visible well before an epoch ended. This schedule and the stopping point are recorded values, not a claim that all 237 planned updates occurred. [S09]

The 31B series’ exact host, per-step wall times, total wall time, and realized dollar cost are not measured in the retained run record inspected for this report. The RunPod runbook contains cost and duration calculations but explicitly presents them as planning estimates, not as realized charges or measured throughput. This paper does not convert those projections into actual costs. [S13]

### 4.2 Serve-shaped v8 series

On December 2 a separate QLoRA run trained on the 31B QAT serving model using a remote container/pod workspace. Its log records a CUDA device with 85,094,825,984 bytes (79.25 GiB) total memory, but the retained log does not identify the GPU model. Training used 776 rows at or below 8,192 tokens and 43 validation rows, rank 16, alpha 32, dropout 0.05, learning rate 1e-4, gradient accumulation 8, and 410 adapted text-layer projections. The script/log records 122.4 million trainable parameters. This is distinct from the 1,896-row 31B series. Serving and the paired screen ran later on the DGX Spark with vLLM. A final read-only query identified the Spark GPU as a GB10; this says nothing about the training device. [S04, S14, S26]

The run reached logged step 30, where held-out evaluation crashed with an AttributeError because a boolean value had no sum method. It resumed from step-20 weights with optimizer state restarted cold. The resumed trajectory saved steps 30 and 40 and continued through logged step 49, after which training stopped by decision. Four adapter files were archived with SHA-256 hashes. The step time in the log ranged from 216.5 to 245.9 seconds, and recorded throughput ranged from 213 to 227 tokens per second. These per-step timings are observed log values; they are not converted to total training hours or dollars. The optimizer restart means the post-resume checkpoints are not a continuous optimizer trajectory from the first run. [S14, S15]

Actual dollar cost is not measured for either the 31B series or v8. The cost figure in this paper is an evidence ledger: it explicitly shows missing cost records, not zero-dollar bars. No rate card, time-billing record, or complete realized run receipt was located for these arms. [S13, S15]

## 5. Instruments and what they can resolve

### 5.1 Nine-task debugging instrument

This was a fixed nine-task subset with task-level patch verification, split into a first-five and last-four shard. The baseline report preserves task identities, success criteria, request captures, returned verification results, exact model routing, process continuity, and cleanup checks. The step-50/100/150/190 results were assembled from verified shard records and reviewed with a corrected step-150 total of 1/9. This instrument can detect a large local regression on this nine-task set and describe failure modes. At nine tasks it cannot reliably rank nearby checkpoints or establish broad generalization. [S03, S09]

The comparison was run under matched per-task budgets, but those limits differ from the competition harness defaults described above. The nine-task set was selected to expose debugging and long-context editing behavior; it is not a random sample of the 129-task competition set. Score differences are counts on this panel, not a leaderboard-score prediction. [S01, S03]

### 5.2 Frozen smoke7 panel

The closeout/dashboard material reports the untuned base at 2/7 and six candidates trained in cycles 2–5 also at 2/7, resolving the same two tasks. In the evidence directory and Drive roots inspected for this paper, the underlying per-task results and raw records for those runs were not found. The 2/7 comparison is therefore a reported aggregate, not an independently audited result here. It can be cited as campaign context, but it is not used to estimate training effects or to select checkpoints. The panel’s full budget and whether it encountered compaction are not measured in retained primary records reviewed. [S16]

### 5.3 Paired four-task serve-shaped screen

The v8 screen fixed four tasks and one prompt hash, 9f8bfa14c699441381b902273d3dee33297c0a5bd1b5e4b4d7f372e8bf53c5c5. For base, step 10, and step 20, retained summary and record files are present; step 40 also has retained summary and record files. The analysis note records step 30 and a repeated step-10 result, but their raw task records were not in the local evidence copy reviewed. This makes step-30 and replication statements secondary-source results. The four-task instrument can show task-specific movement under a fixed prompt; it cannot forecast the 129-task score or identify a stable checkpoint winner. [S04, S05]

The same two tasks were resolved by step 10 and step 40. A guard prompt, adding four lines of tool-discipline guidance to the untuned base, also reached 2/4 and resolved that same pair. Step 10 with the guard prompt fell to 1/4, with two null outcomes. This is evidence that prompt wording is a live causal alternative to adapter weights in this screen. It is not evidence that the guard will generalize or that all adapter effects are prompt effects. [S05]

The archive manifest also states that an adapter and base each resolved 2/4 on four unseen tasks. The raw task records were not present in the retained files enumerated for this report, and the manifest does not expose per-task IDs or outcomes. The tie is marked reported but not independently verified, and it is not combined with the fixed four-task screen. [S15]

### 5.4 E4B 72-episode panel

The brief reports a panel of 72 episodes, with base 2/24, control 3/24, and treatment 2/24, against a rule requiring a gain of three goals. No panel results, task-level records, or primary summary corresponding to that claim were found in the retained local E4B tree or the Drive root inspected. Those values and the failed advancement rule remain unverified claims from the task brief; they are not treated as measured findings. [S12]

## 6. Results

### 6.1 Nine-task checkpoint curve

The verified base resolved four tasks. Step 50 retained three of those tasks and lost fastapi_5624; step 100 retained two and additionally lost rich_3676; step 150 retained one and additionally lost rich_3718; step 190 tied step 150. No checkpoint solved a task the base had failed. The solved sets are strictly nested, but that pattern describes these task outcomes; it does not prove a universal monotone relationship between training steps and capability. [S03, S09]

| Model state | Resolved | Verified solved tasks | Change from previous row |
|---|---:|---|---|
| Untuned 31B base | 4/9 | fastapi_5624; fastapi_14077; rich_3718; rich_3676 | — |
| QLoRA step 50 | 3/9 | fastapi_14077; rich_3718; rich_3676 | −1; lost fastapi_5624 |
| QLoRA step 100 | 2/9 | fastapi_14077; rich_3718 | −1; lost rich_3676 |
| QLoRA step 150 | 1/9 | fastapi_14077 | −1; lost rich_3718 |
| QLoRA step 190 | 1/9 | fastapi_14077 | tie |

The table is also available as paper/tables/results-nine-task.md. Figure 1 plots the same counts. [S03, S09]

The small panel limits inferential strength. The Spark analysis reports three discordant tasks between base and step 190, all favoring base, with exact paired McNemar p = 0.25. That does not establish a statistically reliable effect at conventional thresholds. Checkpoint ranking is likewise unresolved; the report explicitly warns that the nine-task suite cannot settle ranking. We therefore report the observed regression and its behavioral correlates without calling it a statistically established population effect. [S09]

### 6.2 Four-task v8 screen

On the fixed four-task screen, the result sequence was 1/4 for base, 2/4 at step 10, 1/4 at step 20, 1/4 at step 30, and 2/4 at step 40. Step 10’s recorded replicate also scored 2/4, although the retained local evidence has only the summary note for that replicate. A later checkpoint tying step 10 directly contradicts the earlier view that the curve had to decrease monotonically. [S04, S05, S15]

| Model or prompt condition | Resolved | Resolved tasks | Evidence status |
|---|---:|---|---|
| Untuned base, official prompt | 1/4 | fastapi_14492 | summary and raw records retained |
| v8 step 10, official prompt | 2/4 | fastapi_14492; rich_3006 | summary and raw records retained |
| v8 step 20, official prompt | 1/4 | fastapi_14492 | summary and raw records retained |
| v8 step 30, official prompt | 1/4 | fastapi_14492 | committed analysis summary; raw records absent locally |
| v8 step 40, official prompt | 2/4 | fastapi_14492; rich_3006 | summary and raw records retained |
| Base + tool-discipline guard | 2/4 | fastapi_14492; rich_3006 | summary and raw records retained |
| v8 step 10 + guard | 1/4 | fastapi_14492; two null outcomes | committed analysis summary |
| v8 step 10, four-task replicate | 2/4 | recorded as same pair | committed analysis summary; raw records absent locally |
| Base vs adapter, four additional tasks | 2/4 vs 2/4 | not listed in retained manifest | archive-manifest claim only |

The step-10/base pairwise movement is one task on a set of four. Step 10 resolved rich_3006 in 140.5 seconds while base failed to resolve it after 337.6 seconds; those durations are descriptive records for this screen, not evidence of a general speedup. Both base and step 10 resolved fastapi_14492, while both failed fastapi_15763 and rich_3935. Step 40 resolved the same two as step 10; its unsuccessful traces on the other two differ in stopping behavior. The prompt-only guard reaches the same resolved pair as step 10. [S04, S05]

The competition submissions provide context but do not rescue the adapter claim. The December 2 dashboard shows an earlier trained adapter at 0.12, matching the untouched base’s 0.12. It describes the final consumed slot as base plus guard prompt without an adapter, with score not reported at snapshot time; that score is now known and appears in Section 13. No v8 adapter was submitted. The asserted final pending duration and API authorization error were not corroborated by a primary response in the retained evidence. [S06, S15, S27]

## 7. Why training may have subtracted capability

The strongest directly measured mechanism is a mismatch between the task’s terminal action and the SFT corpus. During evaluation, a task is not complete merely because the agent explains its patch; the harness must capture the patch through submit_patch. The training set declared the tool but never demonstrated the call. Nearly all rows ended in assistant prose. This can teach the model to treat a prose answer as a natural endpoint, while the live harness still waits for a submission event. [S07, S09]

The behavioral comparison is consistent with that explanation. On the nine-task instrument, the base reached submit_patch in eight of nine runs, while the adapters reached it in three of nine each (step 150: three of the first five tasks). The base had zero context-wall deaths in nine runs; the adapters together had 16 context-wall deaths among 41 task-runs. Median tool steps were 18 for base and 27–43 for adapters. Step 50 had a median patch size of zero bytes, with five of nine tasks never submitted; step 190 had a median patch of 2,319 bytes but still resolved only one of nine tasks. These are associated measurements, not a randomized mediation analysis. [S09]

The corpus’s end-label conversion gives the hypothesis a concrete software location: source finish was mapped to final assistant text, while a code path existed to emit submit_patch. A follow-up should change only this conversion, record the synthetic action and the post-submit observation separately, and compare it against the original mapping on the same task identities and budgets. It should verify the action itself, patch capture, and test resolution, not just training loss. The current evidence does not include that comparison, so “the missing call caused the score decline” would exceed what was measured. [S09]

The data also includes a structural-call failure mode. The brief described a newline JSON-escape defect. The parser and trace audits support a more precise account. The Gemma parser slices delimited values raw; it does not JSON-unescape them. Real newlines can survive within a delimited value. The malformed signature is a delimiter leak: when the closing value delimiter is missing, later text such as comma-plus-parameter-name is consumed as part of the previous value, and the mandatory key disappears. In a held-out fastapi_14077 fixture, the record reports 39 bad calls across 48 steps, not 39 bad calls among 45 total calls. That denominator correction matters. [S17, S19]

Once a malformed edit call occurred, recovery was poor in the audited trace pool: 244 of 257 malformed edit calls were followed by another edit_file, and none was followed by write_file. The training teacher’s next move after failed edits was usually investigation or rereading, while blind edit retries were a minority. A repeated malformed call therefore looks like an absorbing loop. This suggests a useful targeted remedy—avoid identical retries and inspect or re-read after a rejection—but it does not establish that the prompt rule alone improves verified resolution. [S19]

There are at least two interacting mismatches: examples lack the terminal submission call, and the served prompt asks for escaped newlines in places where the parser preserves the backslash literally. The corpus, by contrast, stores real multiline strings. The parser probe shows that an escaped literal newline does not become a newline before reaching the tool. This makes the prompt instruction semantically risky, but no per-instruction ablation ties it to the 31B checkpoint curve. The prompt guard result in the v8 screen demonstrates that wording can move a four-task score; it does not isolate which wording or prove that the older data mismatch drove the earlier regression. [S10, S17, S05]

## 8. Harness and packaging findings

The compiled serving tool interface contained ten declarations: the nine competition tools plus code_analyzer_agent. The training schema file enumerates nine competition tools; the captured ADK declarations include the additional analyzer. The ADK capture also appends an identity/description line to the system prompt. That changes the rendered serving context and is a train/serve parity issue, but the full prompt-version history is not uniform across all local notes. The stable, directly checked comparison used here is the nine-versus-ten declaration difference and the captured identity-appended field. [S20, S21]

The submission validator documents several hard packaging constraints: adapter weights must be .safetensors, the whole submission must remain below 3 GiB, the served LoRA rank is selected from a closed set (1, 8, 16, 32, 64, 128, 256, 320, 512), and disallowed extensions are rejected. Saving a tokenizer into the adapter directory writes chat_template.jinja, which the competition extension check rejects. These are validated harness rules and packaging guidance, not model-quality results. [S22, S23]

The v8 step-10 checkpoint was archived on Drive with a SHA-256 of f24b4df303ee3844e5b0fdb75a82fcc63c220cc8c8ad14630f56cffdaebf0df and byte length 489,840,816. Step 20, 30, and 40 hashes are also in the archive manifest. The step-10 final submission bundle passed the recorded local submission validator, but the v8 adapter was not sent to Kaggle. Passing packaging validation establishes a valid artifact tree and model routing, not task performance or official acceptance. [S15]

The nine-task traces and four-task screen both make clear that submit_patch is part of the evaluator contract. It captures the patch; no fallback to the current working tree occurs after an empty submission. A zero-byte patch means nothing was captured. This makes termination and submission a first-class capability for the agent, not administrative cleanup. The paper’s emphasis on the missing training action follows directly from this contract. [S22, S24]

## 9. Threats to validity, confounds, and unmeasured items

The nine-task suite is small, purposive, and not a competition sample. Even the complete within-panel drop from four resolutions to one does not by itself estimate full-set performance. The exact paired p-value does not cross a conventional significance threshold, and the suite does not establish checkpoint order. Task selection, tool setup, prompt version, and implementation revisions can all affect outcomes. The matched setup helps compare the recorded arms; it does not make the suite representative. [S03, S09]

The v8 screen is smaller still. A 1/4-to-2/4 movement consists of one additional resolved task; the later step-40 tie and prompt-only base gain prevent a simple dose-response interpretation. The step-30 and repeat-screen records are summarized in a committed findings note but their raw records were absent from the local copy, while the unseen four-task tie appears only in the archive manifest. These numbers remain secondary-source descriptions. The optimizer restart after the step-30 evaluation crash creates another trajectory confound for later checkpoints. [S05, S14, S15]

The smoke7 and E4B claims have no raw records available in the retained evidence reviewed. They are shown as unverified, not as negative or positive findings. The Kaggle status file is a timestamped dashboard snapshot, not a final competition API receipt; it establishes what was shown then, not the status at close. The claimed 403 response, pending duration, and final score are not measured here. [S06, S12, S16]

Dollar costs are not measured for the two key training series. Runbook forecasts are not bills. Main-series wall time and host are unverified from a primary run log. V8 step timings exist, but no complete paid-time or price record was retained. A separate RunPod status snapshot from the repair lane described environment setup failure and no training start at its last recorded check; this paper does not rely on that stale snapshot for final pod state or charge. Section 12 records the live close state and residual storage. [S13, S15, S25]

The raw served-prompt data is too large to copy into this work directory and remains on Spark. This report read the source in place and records its SHA-256 and read-only aggregation command. The paper’s local work was performed in the task directory; the source evidence trees, remote checkpoints, and Drive archive were not edited. A final Spark observation found no matching vLLM or Gemma process and 0% GPU utilization. The later shutdown, including the RunPod state and remaining storage, is recorded in Section 12. [S07, S26]

Finally, several plausible mechanisms are correlated in the same campaign: end-of-task supervision, long-context behavior, prompt escape instructions, ten-versus-nine tool declarations, changes in data rendering, and optimizer trajectory. No single-variable ablation separates these. The causal conclusion is limited to “consistent with” and “worth testing,” not “demonstrated cause.”

## 10. Reproducibility

The nine-task results can be checked from the baseline primary report, verified base JSON, and the Spark verified step-shard records. The combined result review explains why step 150 is 1/9 rather than the earlier 1/5 interim count. Preserve those audit notes; the correction is part of the provenance. [S03, S09]

For the training data, inspect Spark path ~/gemma4/qlora-r2e/artifacts/processed_v2_servedprompt_17472/train.json and verify the SHA-256 in Section 3. Recompute the tool-call aggregation by parsing the JSON rows and counting actual tool_calls by function name, not searching message text. The source itself is 74 MB and was not copied here. The Spark mechanism report and corpus accounting docs provide the independent row/count context. [S07–S11]

For v8, the four checkpoint directories and run log are in Drive at gdrive:gemma4-adapters/2026-12-02-v8/. The branch snapshot is nathanaelguitar/gemma4-developer-agent, branch campaign/v8-serve-shaped-step10-20261202, commit ea4dd22. Screen summaries and raw record files for base, step 10, step 20, and step 40 are in the paper’s cited source tree. Prompt hash, task-file hash, and split-manifest hash are recorded in the v8 PROVENANCE.md. The step-10 archive is reproducible by SHA-256 from the manifest; it is not committed because the model file is about 490 MB. [S04, S05, S15]

The remote audit commands used were read-only: cat or ls for retained reports, pgrep/ps for process observation, nvidia-smi for utilization, and a Python JSON parser for counts over the existing dataset. No training, evaluation, evidence mutation, or destructive command was run during preparation of this paper. Source IDs and exact paths are enumerated in SOURCES.md. [S07, S26]

## 11. What we would do differently

First, define task completion at the data boundary. Every training row should preserve the environment’s true terminal action. If the source has prose-only finish labels, either omit the row from action-supervised training or transform it with an explicit, versioned policy and mark the synthetic action. Before a GPU run, count terminal action types and require nonzero coverage of every action needed by the evaluator.

Second, freeze the serving contract before preparing data. Hash tool declarations, system prompt, identity text, tokenizer, parser version, argument serialization, and grader registry. A train/serve audit should fail when a tool is missing or newly introduced. The parser should be probed with real newlines, backslashes, delimiters, escaped quotes, and required parameters, using the exact production parser.

Third, separate four layers of outcomes: valid tool call, file change, captured patch, and verified task resolution. Report each on every task. A training run that improves valid edits but reduces terminal submissions must not be called an improvement. Likewise, a model that reaches submit_patch with a zero-byte patch has not completed the task.

Fourth, reserve enough evaluation for a paired, task-level comparison on the actual full cap, and hold back a fresh task set for confirmation. Use the same prompt, server, parser, and task budget for base and candidate. Select checkpoints prospectively or report the full curve; do not allow the best tiny-screen checkpoint to become a proxy for generalization.

Finally, record realized wall time, machine, provider charge, inference throughput, pod state, and shutdown receipt in the same immutable run manifest as the checkpoint hashes. Keep a stop plan that distinguishes project services from unrelated user services. At the final Spark check, no matching campaign trainer or vLLM process was present and GPU utilization was zero; the subsequent shutdown was executed and is recorded in Section 12.

---

Evidence mapping and data limitations: see SOURCES.md in the repository root. The tables and figures are preserved separately under paper/tables and paper/figures.

## 12. Shutdown record (2026-12-02)

RunPod was emptied completely: zero pods, zero network volumes, and `currentSpendPerHr` of $0.0000/hr,
against a balance of $56.31. The account carries no residual charge of any kind.

**Spark.** The `lora-multi` container was stopped and retained with its image and mounts. No `vllm` or
`gemma4` process matched, no tmux server was running, and no Gemma systemd unit, timer, or crontab entry
was found. Memory in use was 10.5 GB of 124.6 GB, with 114.1 GB available. GPU utilization was 0% and board
power was 11 W. The GB10 does not support the `nvidia-smi` memory-usage field, so the earlier 4,504 MiB
figure came from a different query; the vLLM allocation is gone. Pre-stop captures are in
`~/gemma4-status/shutdown-logs/`.

**nnrtv6 archive.** Before terminating `nnrtv6otfafixg`, the pod created
`/workspace/unique-artifacts.tar.gz`, a 436 MiB archive with 2,549 tar entries. Its SHA-256 was
`d59d78dbbfd8c793a274aff1eee5ec4595c160ca06e7112235ba991d368c5d35` on the pod, on the Mac, and from
`rclone hashsum sha256` on Drive. The Drive copy is
`gdrive:gemma4-recovered-20261202/nnrtv6-collect-1201/unique-artifacts.tar.gz`; the extracted tree was
also re-tarred onto the Spark at
`~/gemma4-status/rlvr/compaction-teacher-20261201/nnrtv6-collect-1201.tgz` (a different hash because it
was re-tarred). The archive contains collection runs, stage2 material including the organizer corpus and
`local-eval-20261126`, priority inputs including a 913.5 MB `.npz` embedding set, source, logs,
teacher-executor, collector, Neon verification, manifest files, patches, proposals, receipts, and
`SHA256SUMS`.

The following paths were left out of that archive because they were reproducible, cached, scratch, or
verified against the retained Spark copy:

| Excluded path | Size | Why it was safe to exclude |
|---|---:|---|
| `models/` | 23 G | Public Gemma 4 31B weights can be downloaded again. |
| `runtime/` | 8.8 G | Rebuildable virtual environment. |
| `venv/`, `collector/venv` | 86 M + 1.1 G | Rebuildable; freeze files are archived. |
| `collector/wheelhouse` | 841 M | Rebuildable from archived `requirements-pod-v1.txt`. |
| `stage2/gemma4/data` | 9.9 G | Proven identical to Spark: all 189 files in `~/gemma4/data/extracted` had matching sizes, and SHA-256 matched for all 58 snapshot `.tgz` files. |
| `vllm-cache/`, `hf-home/` | 277 M + 532 K | Caches. |
| `proposal-check-*` | 745 M | Scratch directories. |
| `__pycache__` | — | Build artifacts. |

**Transfer note.** The pod-to-Drive `rclone` copy throttled to about 8 KB/s and returned `rateLimitExceeded`.
The same pod sent 436 MB over SSH to the Mac in 32 seconds (about 13 MB/s). The tarball was hash-compared
against the pod on the Mac, uploaded to Drive from the Mac at 4.6 MB/s, and hash-compared again on Drive.
The `logs/`, `manifest/`, and `neon-verifications/` subtrees had already reached Drive through the pod's
`rclone` copy. This records a repeatable workaround for the transfer throttle.

**ilmn8 archive.** The contents of
`gdrive:gemma4-rlvr-outage-20261129/cycle2-20261130/final-adapter` were checked with
`shasum -a 256 -c SHA256SUMS`; all seven adapter files returned `OK` (five parts,
`adapter_config.json`, and `README.md`). The archive contained 48 objects and 2.979 GiB. Only after that
check was `ilmn8qzou2mbul` terminated.

**Final deletion.** Three storages outlived the compute shutdown because they could not be read: the
100 GB pod-local volumes on `bdf9lq597lx6vv` and `k20dyguyq84pje`, and the 150 GB network volume
`qt777odehp` (`gemma4-qlora-workspace`). A pod-local volume mounts only on its own pod's host, and both
pods refused `podResume` with "not enough free GPUs on the host machine" across more than six hours of
retries. The network volume could be inventoried only by attaching it to a pod in US-NC-2, which would have
started one.

The owner's decision on 2026-12-02 was to stop paying for storage that carried no further research value.
All three were deleted; none had been inventoried, and no copy of their contents exists. `qt777odehp` had
to be detached first: 31 exited smoke pods from the November campaign still referenced it, and those were
terminated to release the mount. Deleting it returned RunPod to $0.0000/hr.

**What was lost in that deletion.** The contents of all three volumes are unknown beyond their names and
mount points. `qt777odehp` was named `gemma4-qlora-workspace`, was created on 2026-11-25 by a parallel
session for persistent `/workspace` storage, and was mounted at `/workspace` by the 31 QLoRA smoke-test pods
that had to be released before deletion; it therefore held that campaign's working state. The
`k20dyguyq84pje` volume held a `full-v5` compaction run whose `stop.json` recorded a budget-guard stop before
any export. The `bdf9lq597lx6vv` volume was never attributed to any run. Neither was
verified to be the sole copy of anything, and neither was verified to be reproducible. The step-50 adapter
survives independently on the Spark at `~/gemma4/kaggle-step050-private-source/`, and every checkpoint used
in the reported results is archived on Drive or on the Spark. No number in this paper depends on the
deleted volumes.

### What this record cannot support

This record cannot establish what the three deleted storages contained, because none was inventoried before
deletion. Their contents are unrecoverable. It also cannot state any realized dollar cost for the training
runs; no such cost is measured anywhere in this paper.

## 13. Final standings and the winning solution

Kaggle closed the competition on 2026-12-02 23:59 UTC and marked the final leaderboard verified; the
results were read here directly from the competition API on 2026-12-04. [S27]

**The outcome, stated plainly: no prize.** This was a $65,000, three-place competition hosted by Kaggle
and sponsored by Google DeepMind (Section 2), and this entry finished outside the medals. The rest of
this section records what the score does and does not measure, because in this particular competition
the top of the board and the rest of it are not on the same axis. [S29]

**Our final score is 0.13, not the 0.12 of the deadline-day submission.** The competition reports a
single score per team, and ours comes from submission 59183208, the Cycle-4 RFT adapter submitted on
2026-12-01, whose public and private scores are both recorded. The submission that consumed the last
daily slot on 2026-12-02, 59254452, described as base weights plus a tool-discipline guard prompt and
no adapter, scored 0.08 public and 0.12 private. It was therefore weaker than the adapter already in
the selection, and the final standing is the adapter's. The earlier record's "score not reported at
snapshot time" is resolved by that number; the pending-duration and authorization claims remain
uncorroborated. [S06, S27]

**Where that lands.** The 0.13 block is large: reading the board directly returned 6,100 rows before
rate limiting, and 1,441 of them sit at 0.13, with our row inside that block. A participant's
published count puts the field at 7,238 teams. The bronze boundary, roughly the top 10 percent, falls
inside the 954-team block at 0.17, so 0.13 was outside the medals on any reading. The blocks above us
were 1,694 teams at 0.15, 253 at 0.18, 37 at 0.20, and 3 at 0.22. [S27, S28]

**The first place score of 0.34 does not measure a better agent.** The winning entry is the team of
Yurnero, Alehandreus, and conor. Its writeup, titled "[1st place solution] On the Robustness and
Integrity of SWE Benchmarks" and published on 2026-12-02, is reported by other participants to
describe using defects in the scoring harness so that tests register as passed — including a route
that records a pass without running the test, and one that returns expected values only while the
target test executes — rather than improving the submitted agent. The authors present this as an
investigation of whether SWE-style benchmarks are exploitable, state that they consider it within the
rules, and note that one such route was closed by the organizers on 2026-11-18. Discussion of the writeup
splits between readers who treat it as a useful integrity finding and readers who treat it as
leaderboard manipulation, and the disposition under the rules was still pending when this section was
written. The title and authorship are verified from the writeup page; the mechanism and the pending
disposition are secondary, from participants' summaries rather than from the writeup text read here.
[S28]

**What that does and does not change.** The 0.34 is not evidence that a stronger post-trained agent
exists, so it does not undercut the nine-task result in Section 6. It is equally not evidence for the
adapter claim: a scoring exploit says nothing about whether tool-use supervision helps or hurts. If
Google DeepMind and Kaggle invalidate the entry, the board's best honest score remains 0.22. The same lesson the
nine-task instrument taught — that a number is only as good as the mechanism producing it — applies
to the top of this leaderboard as well. [S28]
