# Data and evaluation: limitations, reproducibility and bias

Notes for issue #22, based on the data audit (`data/unified/reports/data_audit.md`, written by `python Evaluator/data_audit.py --rescore`) and the final test run on 100 code-generation tasks (20 MBPP, 80 LiveCodeBench). They add to Section 7 (Discussion and Limitations) of the final report, *Feedback or Another Try? Evaluating Self-Correction in AI Coding Agents*, and stick to the data and the scoring.

## Limitations

1. **At most 10 hidden tests per task.** Each task is scored on up to 10 hidden tests. MBPP+ has about 106 per task and LiveCodeBench about 38. The 3 largest LiveCodeBench inputs are always kept, so slow code is still caught. But an answer that passes 10 of 10 could still fail a rarer edge case in the full test set, so hidden pass@1 may be slightly optimistic.
2. **Repeated hidden tests count more than once in partial credit.** 10 of the 80 LiveCodeBench tasks have a hidden test that appears more than once, because LiveCodeBench's own lists contain repeats. Pass@1 is unaffected, since a repeat passes or fails the same way. The test pass rate, and so the rubric level (Partial Pass, Mostly Pass), counts each repeat again. The 10 tasks are `abc387_b`, `abc389_a`, `abc389_b`, `abc389_g`, `abc391_a`, `abc393_a`, `abc398_a`, `3674`, `3704` and `3783`.
3. **Four tasks have fewer than 5 distinct hidden tests.**
   - `abc393_a` (2 distinct): a documented exception. Only 4 inputs exist, and the public and hidden tests cover all of them.
   - `abc391_a` (4 distinct): 6 of its 8 possible inputs are tested. `E` and `W` are not.
   - `abc400_g` and `arc195_c` (4 each): hard tasks, which the rule exempts because LiveCodeBench ships few tests for them.

   With so few tests, a wrong answer is more likely to pass by luck on these tasks.
4. **False passes are never retried.** 5 tasks passed the public tests and failed the hidden ones at attempt 0. No retry starts for them, so every strategy is capped at 95%.
5. **Thin MBPP prompts.** An MBPP prompt is one sentence plus a function signature, with no example. Some are unclear about the output format, two contain website links (`mbpp-749`, `mbpp-781`), and one has a typo ("lucid" for "ludic", `mbpp-603`). A model can fail because the prompt is unclear, not because it can't code.
6. **Little public feedback on some tasks.** LiveCodeBench tasks have 1 to 4 public tests. The feedback strategies only ever see the first failing one.
7. **Bug fixing was not part of the final run.** The 140 bug-fix tasks (QuixBugs, HumanEval-Fix) are in the dataset, but they have no public/hidden split, and the final run used code generation only.
8. **Difficulty scales differ.** MBPP difficulty comes from the reference solution's complexity, and LiveCodeBench difficulty comes from the contest site. The two are never compared or merged.

## Reproducibility

- **Data:** the evaluation set and hidden tests are in git (`data/unified/`). The notebooks in `notebooks/` rebuild them (see `data/README.md`). The final run's task list is `data/unified/task_lists/eval100.txt` on the `final_run` branch.
- **Scoring:** scoring version 5, with retry prompts frozen in `AI_models/retry_prompts.py`. Every run records its commit, scoring version and settings in `run_meta.json`.
- **Checks with no API cost:**
  - `python Evaluator/self_test.py` checks the data, scoring and pipeline.
  - `python Evaluator/data_audit.py --rescore` re-checks the dataset and scores 26 known-correct answers twice. It gave the same results on Python 3.9 (pandas 2.3) and Python 3.13 (pandas 3.0).
- **Package versions aren't pinned.** `requirements.txt` lists packages without versions. On pandas 3.0, one self-test check on cost totals differed by $0.0001 because of rounding. Scores were unaffected. Pinning versions is planned.
- **Operating system:** the per-test time limit uses a Unix signal, so scoring must run on macOS, Linux or Colab, not Windows.
- **Randomness:** temperature 0.5 means a rerun gives different answers. That's why the main run was repeated 3 times from the same attempt-0 answers and reported as a mean with a min–max range.

## Possible sources of bias

- **Training-data contamination.** MBPP was published in 2021 and may be in the model's training data, which would make MBPP results look better. LiveCodeBench problems are collected over time to reduce this risk.
- **Narrow task type.** All tasks are single-function or single-program Python problems with English prompts, mostly from contest sites (AtCoder, LeetCode). The results may not carry over to other languages, larger codebases or real development work.
- **Selection by trimming.** The 100 tasks were sampled from the verified pool, stratified by source and difficulty. Claude solved all 27 LiveCodeBench easy tasks at attempt 0, so none of them were retried, and they add nothing to the comparison between strategies.
- **One model.** Every retry strategy uses Claude Sonnet 4.6, the only model tested. Differences between strategies may not hold for other models.
- **Same scoring for every system.** Every system was scored by the same evaluator on the same hidden tests, so scoring itself doesn't favour any system.
