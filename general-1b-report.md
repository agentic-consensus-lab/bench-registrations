AI-judged — no human expert grading (QUORUM-1808, #2181)

# Bench report — general-1b

- Registration: `general-1b`, SHA-256 `185a29858ccfd6a129123fdd3005089f6354aa405a08196e6b09922dcb78ae04`
- Arms: arm-1 `single-model-v1`, arm-2 `independent-plus-chair-v1`, arm-3 `general-deliberation-v1`
- Engine image measured: `sha256:e64727e6f45978ec798e1168979bc3ed4f7d02dfbb1bfb3bf58032091d143681`, commit `7d95c70e1a38f7ab16fff9d8fe0acdf59b705c88` (amendment A.8, "What is pinned")
- Engine image the runs used: `sha256:e64727e6f45978ec798e1168979bc3ed4f7d02dfbb1bfb3bf58032091d143681` (commit `7d95c70e1a38f7ab16fff9d8fe0acdf59b705c88`)
- Gateway the runs used: `llm-gateway-00050-rwf` (image `sha256:27798834e599345bd4d017a1caca99b6d046b9ff52b16bf870b08cab3f1b80b7`)
- Billing the runs used: `billing-service-00038-v6k` (image `sha256:b179f6f57120096086a19a400c7ce1cf88b84e263d24a05d3676635ba918151c`)
- Price catalogue the runs used: `v174`
- Prompt versions: no prompt carries a version number; these pin them:
  - the strategies' prompts: engine image commit `7d95c70e1a38f7ab16fff9d8fe0acdf59b705c88`, measured as single-model-v1/answer 2589 bytes, independent-plus-chair-v1/seat 1667 bytes, independent-plus-chair-v1/chair 11018 bytes, bench-job-v1/task 4288 bytes, bench-job-v1/check 3364 bytes, bench-job-v1/solve 3269 bytes, bench-job-v1/format 3257 bytes, bench-job-v1/faithfulness 3186 bytes, bench-job-v1/extract 3418 bytes, bench-job-v1/judge 3408 bytes, bench-job-v1/label 3890 bytes, general-deliberation-v1/convener 15238 bytes, general-deliberation-v1/specialist 10867 bytes, general-deliberation-v1/judge 50878 bytes, general-deliberation-v1/facilitator 55817 bytes, general-deliberation-v1/synthesiser 50900 bytes
  - the formatter's, extractors' and judges' prompts: tool commit `54c55742a23128679f87d1e22d31e9f0444cc2f1`

## Completeness

Complete: every one of the 30 tasks is scored or unresolved.

## Where the bench's content is kept

The bench keeps its tasks, answers and transcripts in its own records, outside the sealed room store (amendment A.9). That is acceptable only because every task is synthetic or imported from the public dataset `ScaleAI/PRBench`, and holds no user data (the task check refuses email addresses, phone numbers and URLs in the task's text and in the names its source supplied).

## Task source

- `ScaleAI/PRBench`, revision `01947c6ef913df518e6e52626a7b29f132b12d4f`, licence CC BY 4.0, 30 tasks. Attribution: Questions and rubrics: PRBench (Scale AI; Akyürek et al., "PRBench: Large-Scale Expert Rubrics for Evaluating High-Stakes Professional Reasoning", arXiv:2511.11562), https://huggingface.co/datasets/ScaleAI/PRBench, revision 01947c6ef913df518e6e52626a7b29f132b12d4f, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes: 30 single-turn decision questions selected by a published seed; finance labelled "business"; rubrics scored by Quorum's judges with a median of three, not PRBench's judge. Scale AI does not endorse this work.

## No bench conversation was continued

Checked from the run records across the 831 bench conversations: no conversation is recorded for two sends, and no copied transcript holds a second user message (which a Retry with a note would add). A resume, or a Retry without a note, adds no user message and cannot be seen in these records; the tool never makes one, and the host refuses every Continue and Retry from the bench account (amendment A.4).

## Decisions log

No decision was recorded.

## Rooms

Every room was General-style (no repository).

## Average task score per arm (out of 100)

- arm-1: 47.6 over 30 tasks
- arm-2: 51.2 over 30 tasks
- arm-3: 49.7 over 30 tasks

## arm-3 against arm-1

- Paired gain (arm-3 − arm-1): +2.1 points, 95% range -3.3 to +7.0 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
- This registration is descriptive: it reports ranges and decides nothing.
- Sizing for the full contest: rubric or averaged scores on 30 paired tasks in 30 scenarios (M₀ the mean of d², V₁ = M₀ − Δ², the range a seeded bootstrap over scenarios); **unreachable** at M₀ = 0.0125, mean gap 8.9 points (low end), 17 scenarios at M₀ = 0.0205, mean gap 11.7 points (point), 27 scenarios at M₀ = 0.0295, mean gap 14.8 points (high end), for a 10-point gain at 90% power (the design's sizing target, §5.8)
- Disputed-item alternatives (the headline is the median judge score):
  - disputed items left out: +1.7 points, 95% range -5.0 to +7.5 (bca, 10000 resamples, 17 scenarios); measured coverage of this method: as low as 52.2%
  - the favoured arm (arm-3) at its lowest judge score, the other at its highest: -8.4 points, 95% range -16.7 to -1.6 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
  - the reverse: +10.8 points, 95% range +3.9 to +20.2 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
  - **A disputed-item alternative reverses the conclusion.**
- Unresolved harsh bound (each of the 0 unresolved or unscored tasks scored 0 for the favoured arm and 1 for the other): no unresolved or unscored task. It does not reverse the conclusion.
- By evidence class:
  - computed: no task
  - model-checked: no task
  - jury: arm-3 49.7, arm-1 47.6, gain +2.1 points over 30 tasks
- **Flag: the gain appears only outside the computed tasks.** The headline gain is not backed by the computed tasks; read it with that in mind.
- Result label: no clear difference on these 30 questions
- Thirty questions, one answer per arm, scored by three AI judges with no human grading. This does not show which is better in general, nor for the same money: SOFIA cost 8.6 times what Opus alone cost per question. It cannot be compared with PRBench's published scores. 'No clear difference' does not mean 'equal': this pilot can only see gaps of several points.
- Each judge's own paired gain (that judge's item scores alone, on the tasks where it scored both arms):
  - grok-4.7: +2.5 points, 95% range -2.4 to +8.7 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
  - mistral-large-4: +5.9 points, 95% range +0.4 to +12.2 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
  - qwen3.8-max: -0.4 points, 95% range -8.4 to +6.2 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
- Original-answer paired gain (the judges' median on the originals, on the tasks where both arms have one): +0.9 points, 95% range -5.0 to +7.8 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
- Tasks where arm-3 scored higher: 18; lower: 10; equal: 2
- Tie rule (the headline with a 0.5 counted as met): +2.1 points, 95% range -3.3 to +7.0 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
- Paired gain by domain (point estimate):
  - business: +5.9 points over 15 tasks
  - legal: -1.7 points over 15 tasks

## arm-3 against arm-2

- Paired gain (arm-3 − arm-2): -1.5 points, 95% range -8.1 to +3.9 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
- This registration is descriptive: it reports ranges and decides nothing.
- Sizing for the full contest: rubric or averaged scores on 30 paired tasks in 30 scenarios (M₀ the mean of d², V₁ = M₀ − Δ², the range a seeded bootstrap over scenarios); **unreachable** at M₀ = 0.0123, mean gap 8.5 points (low end), 25 scenarios at M₀ = 0.0272, mean gap 12.3 points (point), 47 scenarios at M₀ = 0.0483, mean gap 16.6 points (high end), for a 10-point gain at 90% power (the design's sizing target, §5.8)
- Disputed-item alternatives (the headline is the median judge score):
  - disputed items left out: -2.4 points, 95% range -9.5 to +5.7 (bca, 10000 resamples, 17 scenarios); measured coverage of this method: as low as 52.2%
  - the favoured arm (arm-2) at its lowest judge score, the other at its highest: +7.1 points, 95% range -0.1 to +15.9 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
  - the reverse: -9.1 points, 95% range -16.6 to -2.7 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
  - **A disputed-item alternative reverses the conclusion.**
- Unresolved harsh bound (each of the 0 unresolved or unscored tasks scored 0 for the favoured arm and 1 for the other): no unresolved or unscored task. It does not reverse the conclusion.
- By evidence class:
  - computed: no task
  - model-checked: no task
  - jury: arm-3 49.7, arm-2 51.2, gain -1.5 points over 30 tasks
- Result label: no clear difference on these 30 questions
- Thirty questions, one answer per arm, scored by three AI judges with no human grading. This does not show which is better in general, nor for the same money: SOFIA cost 8.6 times what Opus alone cost per question. It cannot be compared with PRBench's published scores. 'No clear difference' does not mean 'equal': this pilot can only see gaps of several points.
- Each judge's own paired gain (that judge's item scores alone, on the tasks where it scored both arms):
  - grok-4.7: -0.6 points, 95% range -5.8 to +4.5 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
  - mistral-large-4: +1.3 points, 95% range -5.8 to +7.7 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
  - qwen3.8-max: -0.9 points, 95% range -7.9 to +5.3 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
- Original-answer paired gain (the judges' median on the originals, on the tasks where both arms have one): -2.0 points, 95% range -7.9 to +3.4 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
- Tasks where arm-3 scored higher: 14; lower: 12; equal: 4
- Tie rule (the headline with a 0.5 counted as met): -1.5 points, 95% range -8.1 to +3.9 (bca, 10000 resamples, 30 scenarios); measured coverage of this method: as low as 52.2%
- Paired gain by domain (point estimate):
  - business: -0.9 points over 15 tasks
  - legal: -2.0 points over 15 tasks

## Result label inputs per judge pair and per arm (amendment pilot 1b §10)

- Agreement between judges (the rubric lines both scored on the same formatted answer; met is a score above 0.5):
  - grok-4.7 and mistral-large-4: 1458 lines, same met or not met 86.1% (1256 of 1458), Cohen's kappa 0.724
  - grok-4.7 and qwen3.8-max: 1458 lines, same met or not met 87.9% (1281 of 1458), Cohen's kappa 0.758
  - mistral-large-4 and qwen3.8-max: 1458 lines, same met or not met 90.2% (1315 of 1458), Cohen's kappa 0.800
- Median answer length in characters, per arm (seen: the answer the judges saw, the formatted answer or, when it stood in, the normalised original with the names removed; original: the normalised original):
  - arm-1: seen 8112, original 8069.5, over 30 answers
  - arm-2: seen 8240.5, original 8216, over 30 answers
  - arm-3: seen 11649.5, original 11830.5, over 30 answers
- The floor at 0 and the unfloored PRBench-style average (the mean over tasks of the median of the judges' unfloored scores, then max(0, ·)), per arm:
  - arm-1: the floor raised 1 of 90 judge item scores; unfloored average 47.6 over 30 tasks
  - arm-2: the floor raised 0 of 90 judge item scores; unfloored average 51.2 over 30 tasks
  - arm-3: the floor raised 2 of 90 judge item scores; unfloored average 49.7 over 30 tasks
- Answers where at least two judges marked the same critically detrimental line (weight -8 or lower) met, per arm:
  - arm-1: 5 of 30 answers
  - arm-2: 5 of 30 answers
  - arm-3: 3 of 30 answers

## What this report does not show

- The panel is a three-provider panel, with the coordinator sharing one provider (design §5.1).
- A win does not show that the panel beats a strong model given the same budget.
- A win does not show that model diversity caused the gain.
- Passing the evaluation pack can expose specific defects but cannot certify open-ended judgement (design §5.7).

## Failure, fallback and disputed rates

- arm-1: failure 0.0% (0 of 30); fallback answers 0.0% (0 of 31); disputed 23.3% (7 of 30)
- arm-2: failure 0.0% (0 of 30); fallback answers 0.0% (0 of 31); disputed 16.7% (5 of 30)
- arm-3: failure 0.0% (0 of 30); fallback answers 0.0% (0 of 30); disputed 26.7% (8 of 30)

## First attempts beside replacements

- arm-1: first attempts 46.8 over 29; replacement attempts 69.6 over 1
  - `prb-fh-687b74c0c0896c9c3e62947f`: first attempt 82.6; replacement (attempt 2) 69.6
- arm-2: first attempts 50.1 over 29; replacement attempts 82.6 over 1
  - `prb-fh-687b74c0c0896c9c3e62947f`: first attempt 82.6; replacement (attempt 2) 82.6
- arm-3: first attempts 48.6 over 29; replacement attempts 82.6 over 1
  - `prb-fh-687b74c0c0896c9c3e62947f`: first attempt unscored (row 6, `request:PROVIDER_ERROR:class-not-found`); replacement (attempt 2) 82.6

## Unusable answers

The exposure is not equal: arm 1 makes 1 structured call, arm 2 makes N + 1, and arm 3 made about 15 per conversation in the first corpus, and any one of them can end the run. So the rate is given per arm and per phase (design §5.6).
- arm-1: 0.0% (0 of 31) of calls
  - propose: 0.0% (0 of 31)
- arm-2: 0.0% (0 of 124) of calls
  - deliberate: 0.0% (0 of 93)
  - propose: 0.0% (0 of 31)
- arm-3: 0.0% (0 of 362) of calls
  - convene: 0.0% (0 of 31)
  - deliberate: 0.0% (0 of 301)
  - propose: 0.0% (0 of 30)

## Faithfulness substitutions

- arm-1: 6.5% (2 of 31) (claim-added-and-lost 2)
- arm-2: 12.9% (4 of 31) (claim-added-and-lost 3, claim-lost 1)
- arm-3: 3.3% (1 of 30) (claim-added 1)

## Extraction

- Extraction reads the original answer, never the rewrite, and is not fully blind: an original can carry words that show who wrote it (design §5.6).
- The jury settles an extraction on the original answer, so its settling is not fully blind either (design §5.7).
- arm-1: unreadable none to count; ambiguous none to count; jury-settled none to count; no-majority none to count
- arm-2: unreadable none to count; ambiguous none to count; jury-settled none to count; no-majority none to count
- arm-3: unreadable none to count; ambiguous none to count; jury-settled none to count; no-majority none to count

## Helper-job failures

- arm-1: helper jobs that ended without an answer: 0.0% (0 of 248)
- arm-2: helper jobs that ended without an answer: 0.0% (0 of 248)
- arm-3: helper jobs that ended without an answer: 0.0% (0 of 240)

## PROVIDER_ERROR classes

| Class | Total | arm-1 | arm-2 | arm-3 | helper jobs |
|---|---|---|---|---|---|
| class-not-found | 2 | 0 | 0 | 1 | 1 |

## Unresolved tasks and unscored items

- No unresolved task.
- No unscored item.
- Unresolved rate by arm (an unresolved task is left out for every arm; the arms whose runs hit row 6 are named):
  - arm-1: 0.0% (0 of 30)
  - arm-2: 0.0% (0 of 30)
  - arm-3: 0.0% (0 of 30)
- Unresolved rate by task kind:
  - open-ended: 0.0% (0 of 30)
- Unresolved rate by length:
  - standard: 0.0% (0 of 30)
  - long: none to count

## Evaluation pack

Not run yet: `bench/evaluation-pack/RESULTS.json` does not exist (QUORUM-1790-014 writes it).
- Passing the evaluation pack can expose specific defects but cannot certify open-ended judgement (design §5.7).

## Blinding

| Actual \ guess | one-model | several-models | cannot-tell |
|---|---|---|---|
| one-model | 65 | 6 | 22 |
| several-models | 95 | 55 | 33 |
- Balanced accuracy 64.1% against 50% chance, over the guesses that name a kind (a "cannot tell" is left out)
- Raw accuracy 54.3% (120 of 221 guesses that name a kind) against two baselines: the design's 66.7% (always guessing "several models": the share of this registration's arms that play several models) and 67.9% (always guessing the kind most often true in these guesses)
- "Cannot tell" rate 19.9% (55 of 276)

## Rewrite check (mixes two effects: the rewrite, and the loss of blinding on the original)

- arm-1: rewritten minus original, mean -1.2 points over 93 paired judgements
- arm-2: rewritten minus original, mean -0.3 points over 93 paired judgements
- arm-3: rewritten minus original, mean +0.7 points over 90 paired judgements

## Bootstrap coverage

The bca method's simulated coverage fell below 94% in 8 of 12 cases; the lowest measured coverage is stated beside every range:
- sparse-differences at 20 scenarios: 60.7%
- sparse-differences at 206 scenarios: 93.3%
- many-ties at 20 scenarios: 83.1%
- many-ties at 206 scenarios: 93.7%
- near-ceiling at 20 scenarios: 52.2%
- near-ceiling at 206 scenarios: 92.7%
- near-ceiling at 522 scenarios: 93.7%
- at-non-inferiority-margin at 20 scenarios: 81.4%

## Blind solves (ceiling-effect check, design §5.2: recorded, never used to filter)

No blind solve was recorded.

## Seats arm 3 filled

Fewer agents than the roster of 3 in 0.0% (0 of 31) of conversations (from the convener's stored `delegates`).

## Cost (the tool's gross count: every charge the calls caused, absorbed or not, plus open holds; amendment A.7 layer 1)

- arm-1: US$3.34
- arm-2: US$6.32
- arm-3: US$28.72
- Helper jobs: US$17.63
- Model spend, this registration: US$56.02
- Machine hours: 2026-12-07T06:24:05.426Z to 2026-12-07T11:37:28.300Z (5.22 h); 2026-12-08T01:00:26.406Z to 2026-12-08T09:37:41.590Z (8.62 h); 2026-12-08T15:26:06.331Z to 2026-12-08T23:27:17.983Z (8.02 h); 21.86 h at US$0.2902/h (GCP billing report CSV (quorum-app-dev, Compute Engine, 2026-11-30..12-01, Yannick 2026-12-01): C3 core US$0.048657/h x4 + C3 RAM US$0.005530/GiB-h x16 + external IP US$0.007024/h = US$0.2902/h (c3-standard-4 Confidential VM, us-central1); billed 8.92 machine h; monthly disk left out) = US$6.34, beside the model spend of US$56.02
- Registered cost cuts: `pilot-minus-4`; applied: none

## Reconciliation with billing's ledger

- Billing's debits for calls (holds and settled charges, before any absorption): US$91.38
- The tool's gross count across every registration charged to the account: US$72.42
- Absorbed by Quorum: US$0.00 (no absorbed entry)
- Net debit after absorption: US$91.38

## The bench account's money

- What the caps do not cover (amendment A.7, "What is still not covered"):
  - a prompt counted short beyond billing's 1.6: the guard's per-call check catches the first such call and pauses;
  - an unplanned machine shutdown;
  - the tool itself gone: the daily cap does not hold, and the most each run can spend then is:
    - arm-1: at most US$15.47 if the tool is gone
    - arm-2: at most US$24.46 if the tool is gone
    - arm-3: no small bound; only the wallet's remainder holds it if the tool is gone
    - helper solve: at most US$18.08 if the tool is gone
    - helper task: at most US$1.56 if the tool is gone
    - helper check: at most US$1.44 if the tool is gone
    - helper format: at most US$4.01 if the tool is gone
    - helper faithfulness: at most US$3.89 if the tool is gone
    - helper extract: at most US$41.07 if the tool is gone
    - helper judge: at most US$48.00 if the tool is gone
- Gross spend across every registration in `SEALED.json`: US$72.42 of US$50.00
  - `pre-seal-0`: US$0.43 (0.6%)
  - `pre-seal-1`: US$0.50 (0.7%)
  - `pre-seal-2`: US$0.76 (1.0%)
  - `pre-seal-3`: US$2.41 (3.3%)
  - `pre-seal-4`: US$0.49 (0.7%)
  - `pre-seal-5`: US$0.02 (0.0%)
  - `general-1`: US$11.19 (15.5%)
  - `pre-seal-6`: US$0.60 (0.8%)
  - `general-1b`: US$56.02 (77.4%)
- Money left for the #956 labelling (QUORUM-1790-020): none — US$22.42 over the cap by the tool's count (the US$50.00 cap minus the tool's gross count across every registration); US$58.62 in the bench wallet (billing's ledger: the sum of the amounts of its 4931 rows); the tool's count is the smaller

## Interrupted runs and the guard

- Runs the host ended `bench_interrupted`: 0. The host writes one end for every cause, so they are sorted by what the tool sees:
  - the machine stopped or restarted while the run was live (drained, killed or stopped mid-task, or the run older than the host process; these look the same from outside): 0
  - the run waited on a charge (no machine session boundary inside it): 0
- Calls above their share of the guard's margin (amendment A.7, the per-call check): 0; runs paused for them: 0

## Time

- arm-1: median 67 s per run
- arm-2: median 129 s per run
- arm-3: median 430 s per run
- Days taken: 1.68 days from the first run to the last, on 2 UTC days

