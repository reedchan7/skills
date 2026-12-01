# Speak human evaluation

The current release is **1.1.0** ([`skills/speak-human/SKILL.md`](../../skills/speak-human/SKILL.md), 49 lines / 671 words / 5,007 bytes vs. `1.0.0`'s 93 lines / 781 words / 5,429 bytes). Its normative rules match frozen [`snapshots/v1.1.0.md`](./snapshots/v1.1.0.md) verbatim; the only post-audit hygiene change replaces the L43 worked example (which previously overlapped `reg-focus-cache`) with an unrelated timezone-export example plus an explicit illustrative-only disclaimer.

## Independent held-out & historical benchmarks (`run_eval_v11.py`)

[`run_eval_v11.py`](./run_eval_v11.py) runs a 3-gate benchmark (boundary-aware deterministic checks, counterbalanced dual-model blind judging, and cross-model proxy-reader QA) reading strictly from frozen snapshots with SHA-256 verification on `--resume`, per-model aggregation, and `--include-evidence` full answer/judgment export:

1. **Primary evidence — Unprimed independent held-out ([`cases-v1.2-independent.json`](./cases-v1.2-independent.json))**: 6 brand-new cases authored by an isolated `claude-fable-5-2` session (`--safe-mode --tools ""` in `/tmp`, no access to `SKILL.md` or prior fixtures) with strictly question-scoped `reader_questions`. Tracked export with full answers and judgments: [`results/v1.2.0-independent.json`](./results/v1.2.0-independent.json). On this suite (`claude` + `kimi` generators, `claude_fable` + `kimi` dual judges, `0 blocked`), `v1.1.0` beat both `v1.0.0` (23W–14L–11T, pair consensus 12–7) and the trimmed 618-word `v1.2.0` experiment (21W–15L–12T, pair consensus 11–6) with the fewest material errors, which is why `1.1.0` remains the shipped release.
2. **Historical author-authored dev/targeted suites** (not independent blind held-outs): [`cases-v1.1.json`](./cases-v1.1.json) ([`results/v1.1.0-benchmark.json`](./results/v1.1.0-benchmark.json), [`results/v1.2.0-regression.json`](./results/v1.2.0-regression.json)) and [`cases-v1.2-heldout.json`](./cases-v1.2-heldout.json) ([`results/v1.2.0-heldout-contenders.json`](./results/v1.2.0-heldout-contenders.json)). Note that these earlier JSON summaries omit raw answer bodies and `agy` runs included user profile rules; see full caveats in [current results](../../docs/research/speak-human-current.md).

Reproduce the independent held-out suite:

```sh
python3 evals/speak-human/run_eval_v11.py generate \
  --cases evals/speak-human/cases-v1.2-independent.json \
  --models claude kimi \
  --arms brief v1_0_0 v1_1_0 v1_2_0 \
  --output evals/speak-human/runs/new-v11-independent --jobs 6
python3 evals/speak-human/run_eval_v11.py judge --run evals/speak-human/runs/new-v11-independent --models claude kimi --baseline v1_0_0 --candidate v1_1_0 --judge-model claude_fable --jobs 2
python3 evals/speak-human/run_eval_v11.py judge --run evals/speak-human/runs/new-v11-independent --models claude kimi --baseline v1_0_0 --candidate v1_1_0 --judge-model kimi --jobs 4
python3 evals/speak-human/run_eval_v11.py reader --run evals/speak-human/runs/new-v11-independent --models claude kimi --arms brief v1_0_0 v1_1_0 v1_2_0 --reader-model kimi --grader-model claude --jobs 4
python3 evals/speak-human/run_eval_v11.py summary --run evals/speak-human/runs/new-v11-independent --models claude kimi --include-evidence --output evals/speak-human/results/new-v11-independent.json
```

## Historical 1.0.0 notes

The initial 1.0.0 release selected necessary content first, then used paragraphs,
labelled points, or sections according to its complexity. The 1.0.1 concision
comparisons remain evidence for those development snapshots, not new tests of the current release.
The v11/1.0.0 judgments below are historical, not current user acceptance. Historical version labels and hashes are unchanged; use the hashes to distinguish snapshots from the release.
See `cases-concision.json`, `results/concision-1.0.1.json` for the first focused comparison,
`results/concision-1.0.1-final.json` for the intermediate attempt, and
`results/concision-1.0.1-release.json` for the 1.0.1 shortened guide. All retain actual answers and hashes;
the question-specific meanings replace the earlier tendency to require every source detail.
Start with [current results](../../docs/research/speak-human-current.md) and
[final confirmation protocol](./PROTOCOL-final.md).

The current release's [installation record](./results/install-current.json) records
the exact `1.1.0` source hash (`0de0091e...`) and verifies SHA-256 parity across 21
agent directory entries plus the shared hub (filesystem link/hash checks only; earlier
`1.0.0` native runtime discovery checks live in git history).
Installation checks establish availability, separately from writing-quality tests.

Fresh sessions alone do **not** isolate global instructions or installed skills.
Use `isolated.py --clean` for Claude, Gemini, GLM, and DeepSeek. OpenCode uses an
empty child XDG configuration, disables external/project/Claude discovery, and
uses a minimal text-only agent; Claude uses safe-mode with skills/tools disabled.
Authentication is preserved. Grok's system override still showed about 32k input
tokens on a tiny probe and is not a verified clean route. GPT/Kimi and prior
seven-family results are existing-profile observations. No global settings change.

The continuation uses one task per fresh session. Its historical design is in
[PROTOCOL-v2.md](./PROTOCOL-v2.md), [development cases](./cases-v2-dev.json), and
[independently authored held-out cases](./cases-v2-heldout.json). The earlier batch
evaluation below is archived evidence, not the current acceptance method.

```sh
python3 evals/speak-human/isolated.py --clean --cases evals/speak-human/case-final-transfer.json --models claude gemini-api deepseek-api --arms brief skill --output evals/speak-human/runs/new-run
python3 evals/speak-human/assess.py --cases evals/speak-human/case-final-transfer.json --baseline evals/speak-human/runs/new-run --candidate evals/speak-human/runs/new-run --output evals/speak-human/runs/new-assessment --swap
python3 evals/speak-human/reader.py --run evals/speak-human/runs/new-run --output evals/speak-human/runs/new-reader
```

Each output directory must be new. Model calls use existing local credentials;
no secrets are exported. Generation prompts exclude answer keys and reader questions.
Raw runs are gitignored; tracked result exports retain actual answers and judgments.
Run `python3 evals/speak-human/export_evidence.py` to refresh continuation exports.
Frozen cases are now public regression fixtures, not future unseen tests.

## Archived initial method

Eight synthetic cases compare the same model and raw task under three conditions:
no writing skill, a one-sentence brevity prompt, and the frozen candidate skill.
The generator receives `id`, `request`, and `source` only. `required` is a private
semantic checklist during execution; it is disclosed here for reproducibility.
These authored fixtures are regression evidence, not independent held-out cases.

Predeclared gates, before generation:

- No material omission, unsupported addition, changed certainty, or format error
  in any candidate answer. A strong average cannot cancel an individual failure.
- Score clarity, causal coherence, decision usefulness (where relevant), natural
  language, and economy on 0–4 anchored scales. A material error vetoes preference.
- A useful measured advantage requires at least +0.3 macro-mean quality versus
  each baseline and more pairwise wins than losses, with no new material failure.
  Ties and near-ceiling baselines must be reported; shorter alone is not a win.
- Report characters descriptively, never as semantic preservation or token cost.
- Separate blocked calls from bad answers. Freeze every attempt and model identity;
  do not replace models or cherry-pick reruns. Timeouts stop the entire process
  group. API-backed Claude calls have a per-call USD 1.50 budget cap.

Each model receives the eight independent tasks as one batch, in a fresh session
per arm. The shared JSON transport is outside the simulated answer: its values
contain the actual user-facing output. This reduces call overhead but permits
cross-case influence; it is not a multi-turn or tool-execution benchmark.
Native agent system prompts and account settings differ across providers. Compare
arms *within* each runtime; this is not a ranking of model families.

Claude Code performs a read-only, anonymous evaluation of each pair against the
raw requests, sources, and semantic checklist. It receives neither the skill nor
arm/model labels. Machine checks cover JSON transport and exact-format constraints
only. The author audits material findings and records any disagreement explicitly.
A single model judge has bias; human comprehension has not been experimentally
measured. No claim of universal information-loss prevention is warranted.

Run `python3 evals/speak-human/run.py --help`. Runs are gitignored; tracked results
retain answers, anonymous grading, hashes, and failure metadata so the conclusions
remain reviewable without local raw logs. Model calls use existing local login
profiles and synthetic data. The runtime skill has no evaluator dependency.

## Run and inspect

```sh
python3 evals/speak-human/run.py --output evals/speak-human/runs/my-comparison
python3 evals/speak-human/grade.py evals/speak-human/runs/my-comparison --output evals/speak-human/runs/my-grading
python3 evals/speak-human/summarize.py --runs evals/speak-human/runs/my-comparison --judges evals/speak-human/runs/my-grading --output evals/speak-human/results/my-comparison.json
python3 evals/speak-human/audit_final.py --runs evals/speak-human/runs/my-comparison --output evals/speak-human/runs/my-source-audit
```

Every output directory must be new. `--models` and `--arms` bound a run; default
models use the seven working routes discovered on this machine. Availability is
time-specific. The CLI profiles remain user-owned. The scripts never install a
model, change a global provider, purchase credits, or retry a failed model call.
The runner snapshots source and protocol, saves all raw responses and exit status,
and marks unusable transport as blocked. Manual wrapper recoveries in this study
are explicit in collected manifests; they do not alter individual answer strings.

V1/V2 were development comparisons; V3 was the initial single-arm regression
pass. See [research and results](../../docs/research/speak-human-2026-09-14.md).
That initial preservation gate failed and stable quality uplift was not demonstrated.
The final source audit uses a structured-output schema and the actual user/source,
without the private checklist: this reduces unjustified field-placement expectations
found in earlier judging. All raw judgments remain model opinions until checked
against the source, even when they satisfy JSON Schema.
