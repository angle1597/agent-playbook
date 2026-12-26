# Ask vs guess, harness self-improvement gates, eval tolerance (2026-12-26)

Sources: MultiVerse arXiv:2611.37957 (2026-11-27, reported 2026-12-25/26); RSIBench arXiv:2612.41450 (2026-12-24); Titrate arXiv:2612.40453 (2026-12-24, ICLR 2027). All preprints, author-measured, unreplicated.

## Ask vs guess (MultiVerse)
- 35 simulated apps, 809 tools, 796 delegation tasks, 71,280 attempts; best 70.0% mean success, overall mean 49.2%, only 32.9% of tasks passed all 3 runs.
- In 29.5% of multi-turn attempts agents never asked for a detail that existed only with the user; those guesses succeeded 4.7% of the time.
- 30.6% of failed instruction-following attempts reached the right outcome by a forbidden route.
- Rules: golden task sets must include "detail only the user has, correct action is to ask" items; report ask-rate and guess success separately; score outcome and route compliance separately; report pass^3, not single-run pass.

## Harness self-improvement gates (RSIBench)
- Fixed-weight models revising their own Pi harness: held-out lift +0.55 to +8.33pp across 7 models, but each cell is one 5-round search with 8-15 held-out tasks/domain, and the unedited baseline swung 33.33-66.67% on Terminal — wider than any gain. A 30-round run spent $1,319, accepted zero revisions, still scored 66.67% held-out.
- Rules: self-upgrade claims need a sealed held-out set disjoint from training; measure unedited-baseline run-to-run swing first, gains inside the swing are not improvements; report cost per task and accepted-revision count, including zero.

## Eval tolerance (Titrate)
- Specify acceptable score error first, then adaptively select tasks (IRT) and stop when calibrated error is small enough; stopping calibrated by replaying on historical agents with full answers.
- At 4-point tolerance / 95% target coverage: 91-97% coverage, SWE-bench Verified averaged 112/500 tasks; selective reruns ~20% fewer runs than uniform. Under distribution shift default coverage fell to 85%.
- Rules: eval reports state tolerance and coverage target, not just N tasks; rerun only uncertain tasks; keep historical results — they are the calibration set for stopping.
