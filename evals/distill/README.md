# Distill Skill Evaluation

Isolated, multi-model benchmark and three-gate evaluation suite for [`skills/distill/SKILL.md`](../../skills/distill/SKILL.md).

## Datasets

- [`cases-dev.json`](./cases-dev.json) — 6 development cases used for failure-mode discovery and skill iteration:
  1. `dev-incident-rca`: Verbose incident RCA & gray-release readiness dump with a buried finance/DB migration blocker and optimistic closing sentence trap.
  2. `dev-arch-options`: Sprawling 4-option queue architecture comparison with hard team/infra/SQL-audit constraints and measured staging benchmarks.
  3. `dev-handover-ops`: High-stakes shift handover with 3 distinct counts (`418` raw vs `390` deduped vs `366` eligible + `24` held), exact CLI commands, 3 abort rules, and retracted pinned instructions.
  4. `dev-research-en`: English gateway rate-limiter synthesis mixing measured staging p99 numbers, an unverified vendor blog claim, and a resolved historical Redis config issue.
  5. `dev-already-tight`: Negative control (already concise 3-sentence TLS window notice) testing against header bloat and invented reasons.
  6. `dev-partial-diagnosis`: Unresolved intermittent `502` investigation with two unconfirmed suspects, testing against premature root-cause fabrication.
- [`cases-heldout.json`](./cases-heldout.json) — 4 unseen transfer cases evaluated after freezing the revised candidate (`holdout-pr-review`, `holdout-llm-routing`, `holdout-clinic-trial-en`, `holdout-bare-json`).

## Three Evaluation Gates

1. **Deterministic Gate (`metrics`)**: Compression ratio ceiling (`max_char_ratio`), verbatim token/CLI preservation (`exact_tokens`), zero chatbot wrapper residue, zero added decorative emojis, and strict bare-JSON contract compliance where requested.
2. **Blind Counterbalanced Source Audit & Pairwise Judge (`judge`)**: Evaluates each candidate pair in both `(A, B)` and swapped `(B, A)` orders against `required_invariants` and FineSurE/Layer-Cake error classes (`hallucinated_claim`, `certainty_inflation`, `condition_or_negation_drop`, `misleading_anchor`, `self_contradictory_recommendation`, `format_violation`). Material faithfulness errors veto style preference.
3. **Blind Proxy-Reader Comprehension QA (`reader`)**: A fresh model session receives *only* the distilled output (never the source) and answers decision-critical `reader_questions`, graded against `reference_answers`.

## Reproduction Commands

Raw run directories under `evals/distill/runs/` are gitignored; tracked summaries live under `evals/distill/results/`.

```bash
python3 evals/distill/run_eval.py generate \
  --cases evals/distill/cases-dev.json \
  --models agy deepseek kimi \
  --arms naive brief skill \
  --output evals/distill/runs/dev-run

python3 evals/distill/run_eval.py judge \
  --run evals/distill/runs/dev-run \
  --baseline brief --candidate skill --judge-model agy --swap

python3 evals/distill/run_eval.py reader \
  --run evals/distill/runs/dev-run \
  --arms naive brief skill --reader-model deepseek

python3 evals/distill/run_eval.py summary \
  --run evals/distill/runs/dev-run \
  --output evals/distill/results/dev-summary.json
```
