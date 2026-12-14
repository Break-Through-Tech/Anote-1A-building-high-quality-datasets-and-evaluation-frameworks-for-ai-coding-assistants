# Evaluating AI Coding Assistants with Anote

Can a coding assistant fix its own Python solution after seeing a failed test? In Break Through Tech’s Fall 2026 AI Studio, we built a benchmark for Anote to measure how often a retry repairs the code, whether the fix holds up on unseen inputs, and what each repair costs.

---

### 👥 **Team Members**

| Name | GitHub | Contribution |
|---|---|---|
| Dia Dana | [@DiaHere](https://github.com/DiaHere) | Unified the datasets, built the hidden-test scoring and retry loop, and ran the full benchmark and repeats. |
| Harold Ponce Saldivar | [@HaroldPonce22](https://github.com/HaroldPonce22) | Built model baselines, the scoring rubric, retry prompts, and the command-line tool that generates the results charts and tables. |
| Nebiyu Habtemariam | [@nebabtew](https://github.com/nebabtew) | Integrated Anote’s Panacea coding agent, connected it to the shared task loader, and verified the comparison setup with a smoke test. |
| Viviana Romero | [@VeritableVivi](https://github.com/VeritableVivi) | Curated an initial code-generation dataset and built the tracker for token usage and API costs. |

---

## 🎯 **Project Highlights**

- Curated 240 Python tasks from four benchmarks and built an evaluator for five test formats, including function calls and programs that read from standard input.
- Compared four retry strategies on the same 100 code-generation tasks. Asking Claude to explain a failing test and revise its code raised hidden-test accuracy from 77% on the first answer to 85.3% on average.
- Found five first answers that passed every public example but failed a hidden test. Those tasks illustrate a limit of an assistant that stops revising as soon as its visible tests pass.

---

## 🧪 **Experiment settings**

All Claude strategies used `claude-sonnet-4-6`, temperature 0.5, a 4,096-token output limit, and up to three retries. We froze the prompts before running the test set. Two repeat runs reused the original 100 first answers, so the reported ranges capture variation in the retries. The project tracked API usage against a $50 budget with a $47 stopping threshold. [Experiment protocol](Optimizer/LOOP.md) · [Usage log](https://github.com/Break-Through-Tech/Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants/blob/d4e8b4a1a243b060337b495b24479e620bf30059/runs/usage_log.csv)

If a retry hit the token limit before producing a complete code block, every strategy received one follow-up request for final code. The two strategies with test feedback also told the generator when its previous answer had been cut off. Run reports break out results for tasks affected by this limit.

---

## 👩🏽‍💻 **Setup and Installation**

Use Python 3.11 on macOS or Linux. The scorer uses Unix signals for timeouts. From a terminal, clone the repository, check out the revision containing the saved experiment runs, install the dependencies, and run the offline self-test.

```bash
git clone https://github.com/Break-Through-Tech/Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants.git
cd Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants
git switch --detach d4e8b4a1a243b060337b495b24479e620bf30059
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python Evaluator/self_test.py
```

**Reproduce the published tables and charts** from the saved runs without an API key. The command writes the outputs to `data/results/presentation/2026-11-18_claude_test_eval100_1/`.

```bash
python Optimizer/presentation.py \
  data/results/2026-11-18_claude_test_eval100_1 \
  data/results/2026-11-25_claude_test_eval100_1 \
  data/results/2026-11-25_claude_test_eval100_2 \
  --panacea panacea_run.json
```

**Try the loop** with `python Optimizer/loop.py mock --split test --ids pilot.txt` for an offline pilot. For a paid Claude run, copy `.env.example` to `.env`, set `ANTHROPIC_API_KEY`, and run `python Optimizer/loop.py claude --split test --ids eval100.txt`. Panacea uses a separate environment. [Panacea setup](panacea_config.md)

**Rebuild the dataset** by running the [code-generation notebook](notebooks/code_generation_EDA_pipeline.ipynb) and the [bug-fixing notebook](notebooks/bug_fixes_EDA_pipeline.ipynb), followed by the [unified dataset notebook](notebooks/unified_dataset.ipynb). In Colab, clone the repository and change into `notebooks/` first. The finished dataset and hidden tests are included in the repository.

---

## 🏗️ **Project Overview**

Anote’s challenge was to evaluate the reliability of coding assistants. A developer who sees a proposed solution pass the examples still needs to know whether it handles other inputs. We used public test failures as feedback and reserved separate tests for scoring. A fresh attempt on the same problem served as the control, letting us estimate how much a failing example adds beyond giving the model another chance. [AI Studio challenge brief](Challenge-Project-Overview.md)

---

## 📊 **Data Exploration**

| Source | Tasks in the evaluation set | Task and coverage |
|---|---:|---|
| MBPP | 20 | Generate a Python function from a short description. MBPP+ supplies additional inputs for hidden tests. |
| LiveCodeBench | 80 | Solve contest problems across 27 easy, 27 medium, and 26 hard tasks using function calls or standard input/output. |
| QuixBugs | 40 | Repair buggy algorithm implementations. |
| HumanEval-Fix | 100 | Repair Python functions against supplied tests. |

We standardized prompts, entry points, and tests into a shared JSONL schema, removed duplicate tasks, and kept a separate pool of 514 tasks. For code generation, we removed hidden inputs that duplicated public examples and capped hidden tests at ten per task. For LiveCodeBench we retained the largest inputs to catch solutions that slow down at scale. The 140 bug-fixing tasks have public tests only, so the hidden-test experiment covers the 100 code-generation tasks. [Dataset and validation rules](https://github.com/Break-Through-Tech/Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants/blob/d4e8b4a1a243b060337b495b24479e620bf30059/data/README.md)

![Four panels comparing task counts, prompt lengths, test counts, and reference solution lengths for MBPP and LiveCodeBench](data/code_generation/reports/code_generation_comparison.png)

*Figure 1. Before selecting the evaluation set, the median prompt was 18 words in MBPP and about 270 in LiveCodeBench. Read the difficulty groups within each source. MBPP’s labels use reference-code complexity, while LiveCodeBench uses contest-platform ratings.* [EDA summary statistics](data/code_generation/reports/code_generation_summary_by_source.csv)

---

## 🧠 **Model Development**

We used pretrained models and developed the prompts, scoring rules, and stopping criteria. Each task began with one zero-shot Claude answer. A public-test failure sent the same answer into four strategies. Once a strategy passed the public tests, the evaluator carried that solution forward.

| Retry strategy | Information available on the next attempt |
|---|---|
| Ask again (control) | The original problem, with a fresh request for code. |
| Bare retry | The previous solution and a message that it failed. |
| Reflect and fix | The previous solution and its first failing public test. Claude explains the failure and revises the code in one response. |
| Critic and fix | A separate Claude call diagnoses the failing test. The generator then uses the critique to revise the code. |

The scorer executes the submitted solution and records outcomes such as wrong answers, exceptions, and timeouts. Custom checkers accept multiple valid outputs where the problem permits them. We also ran Anote’s Panacea agent on the same task list for a system-level comparison. [Evaluator](Evaluator/evaluator.py) · [Retry prompts](AI_models/retry_prompts.py) · [Panacea configuration](panacea_config.md)

---

## 📈 **Results & Key Findings**

**Hidden pass@1** is the percentage of tasks whose selected solution passes every hidden test. For retry strategies, the table scores the solution retained after up to three retries. Costs include the first answer and any retries across all 100 tasks. Retry rows show means across the original run and two repeats.

| System | Hidden pass@1 | Range across runs | Cost per 100 tasks |
|---|---:|---:|---:|
| Claude, first answer | 77.0% | Single run | $2.08 |
| Ask again (control) | 82.0% | 81–83% | $4.12 |
| Bare retry | 84.0% | 83–85% | $3.66 |
| Reflect and fix | 85.3% | 84–87% | $4.22 |
| Critic and fix | 84.7% | 84–85% | $4.04 |
| Panacea agent | 72.0% | Single run | $4.09 |

![Mean gain over the ask-again control on the 18 tasks that entered the retry loop](https://github.com/Break-Through-Tech/Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants/blob/d4e8b4a1a243b060337b495b24479e620bf30059/data/results/presentation/2026-11-18_claude_test_eval100_1/charts/rq1_gain_vs_control.png?raw=true)

*Figure 2. Of the 18 tasks that failed the first public tests, reflect and fix repaired 8.3 on average, compared with 5.0 for the control. That is a 19-percentage-point gain on retried tasks, or 3.3 points across the full benchmark. With only 18 paired tasks, none of the strategies beat the control at the Holm-adjusted 0.05 significance threshold in any run.* [Results by repeat](https://github.com/Break-Through-Tech/Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants/blob/d4e8b4a1a243b060337b495b24479e620bf30059/data/results/presentation/2026-11-18_claude_test_eval100_1/slides.md)

Bare retry had the lowest mean retry cost per repair ($0.23). Panacea passed the public tests on 80 tasks, including ten that failed hidden tests. Two failed Panacea calls counted as unsuccessful tasks. [Metric tables](https://github.com/Break-Through-Tech/Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants/blob/d4e8b4a1a243b060337b495b24479e620bf30059/data/results/presentation/2026-11-18_claude_test_eval100_1/tables/headline.csv)

---

## 🚀 **Next Steps**

- Expand the set of tasks that fail the first public tests and repeat the experiment with fresh first answers to measure variation across the whole pipeline.
- Add independent hidden tests to the bug-fixing set so the same protocol can measure whether a patch generalizes beyond the reported bug.
- Study the five public-only passes. Add public examples that expose missed edge cases, then evaluate the revised stopping rule on a fresh held-out set.

---

## 📝 **License**

[Advisor-approved license name and link]

---

## 📄 **References**

The [dataset guide](https://github.com/Break-Through-Tech/Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants/blob/d4e8b4a1a243b060337b495b24479e620bf30059/data/README.md) documents source selection and hidden-test construction. The [experiment protocol](Optimizer/LOOP.md) defines the comparisons, and the [run index](https://github.com/Break-Through-Tech/Anote-1A-building-high-quality-datasets-and-evaluation-frameworks-for-ai-coding-assistants/blob/d4e8b4a1a243b060337b495b24479e620bf30059/data/results/runs_index.md) identifies the three completed benchmark runs used here.

---

## 🙏 **Acknowledgements**

Thank you to Anote Challenge Advisor Natan Vidra and AI Studio Coaches Haziel Andrade and Bhavya Gopal for guiding the project, and to Break Through Tech for organizing the Fall 2026 AI Studio.