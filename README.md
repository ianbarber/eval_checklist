# Eval design and review checklist

## Purpose and construct validity

- [ ] **State the intent.** What capability do we want to assess, under what conditions, and why?
- [ ] **Define the measurement.** Describe the task and the observable result. What part of the [intended capability][validity] could the score miss?
- [ ] **Justify the score.** Specify how cases earn credit, how scores combine and which failures override the total. Explain how those choices serve the intent.

> **Intent** — Can the agent resolve support tickets?
>
> **Measure** — Percentage of tickets for which it selects the correct policy from four options.
>
> **Limit** — The agent could score 100% without ever applying a policy or resolving a ticket.

## Tasks

- [ ] **Choose representative cases.** Sample the work named in the claim. Report [typical cases and stress tests][design] separately.
- [ ] **Test both sides of a decision.** Where appropriate, pair a case that [requires action with one that forbids it][agents].
- [ ] **Try a trivial strategy.** Always answer A, predict the most common label or do nothing. Could that [shortcut][hf] earn a misleading score?
- [ ] **Check [discriminative power][power].** Can the eval detect a meaningful difference above run-to-run noise? Pilot with a known capability gap. Check whether tasks are too easy or hard to reveal it.
- [ ] **Protect held-out cases.** Keep final tests and their [near-duplicates][dedup] out of tuning and prompt examples.

## Grading

- [ ] **Check the [actual outcome][outcomes].** Verify each required result and check for forbidden side effects. Avoid [hidden requirements][audit] and accept valid alternative methods.
- [ ] **Test the grader.** Confirm that a reference solution and a valid alternative pass. Check that a plausible near miss fails.
- [ ] **Use code for objective checks.** For model judges, use one yes/no question per criterion. Measure [false passes and false failures][judge] against held-out human labels.

## Execution and results

- [ ] **Reproduce the result.** Preserve the exact data, code and grader. Record [model, provider, harness][farm], prompts, tools and limits. Have someone else rerun from a clean state and check agreement within expected variation.
- [ ] **Match trials to the claim.** State the attempt budget. Distinguish first-try success, success at least once in *k* attempts and success on [all *k* attempts][tau].
- [ ] **For comparisons, name the baseline.** Run both systems on identical cases. Report a [confidence interval for the paired difference][stats], grouping repeats by task.

## Maintenance

- [ ] **Audit passes and failures.** Inspect [sample traces][agents] for scoring or setup errors. Version changes to cases and graders. Rerun comparisons when scoring changes.

## Literature

### Purpose and task design

- Bean et al., [Measuring what Matters][validity] — Assess whether tasks and scoring rules support the claimed capability.
- OpenAI, [Evaluation best practices][design] — Set success thresholds and sample cases from production.
- Anthropic, [Demystifying evals for AI agents][agents] — Turn bug reports into tests and cover when the agent should hold back.
- Lee et al., [Deduplicating Training Data Makes Language Models Better][dedup] — Detect overlap between training and test sets.

### Grader design and audits

- Hugging Face, [How to build and maintain an agentic evaluation][hf] — See how a shortcut got all eight ratios right without fitting a single curve.
- Eugene Yan, [Lessons from 12 Evals][outcomes] — Spot graders that reject valid work or reward incomplete answers.
- Hamel Husain and Shreya Shankar, [How do I know if I can trust my automated eval?][judge] — Measure missed failures and false alarms against human labels.
- OpenAI, [Why we no longer evaluate SWE-bench Verified][audit] — Recognize hidden requirements, overly specific tests and leaked solutions.

### Reliability and comparison

- Ai2, [Fluid language model benchmarking][power] — Distinguish how often models solve a task from how well it separates them.
- farmersrice, [Avoidable mistakes in evals][farm] — Investigate whether the harness or inference provider changed the score.
- Yao et al., [τ-bench][tau] — Check final database state and measure consistency across repeated attempts.
- Evan Miller, [Adding Error Bars to Evals][stats] — Plan sample sizes and compare systems on the same tasks.

[design]: https://developers.openai.com/api/docs/guides/evaluation-best-practices
[agents]: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
[audit]: https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/
[outcomes]: https://eugeneyan.com/writing/public-evals
[hf]: https://huggingface.co/blog/agentic-evals
[judge]: https://hamel.dev/blog/posts/evals-faq/how-do-i-know-if-i-can-trust-my-automated-eval.html
[farm]: https://farmersrice.me/blog/avoidable-mistakes-in-evals/
[tau]: https://arxiv.org/abs/2406.12045
[stats]: https://arxiv.org/abs/2411.00640
[dedup]: https://arxiv.org/abs/2107.06499
[validity]: https://proceedings.neurips.cc/paper_files/paper/2025/hash/1967e0fc3aa6cbbace562f5cb8e3954e-Abstract-Datasets_and_Benchmarks_Track.html
[power]: https://allenai.org/blog/fluid-benchmarking
