---
name: speak-human
description: Explain answers, mechanisms, findings, and recommendations in plain, natural language calibrated to the reader, without losing decisive facts or conditions. Use when the user asks to 说人话, 说明白, 讲重点, explain plainly, drop jargon, clarify a confusing reply, or phrase technical findings for product, QA, or stakeholders (for condensing long documents into a structured digest, prefer distill).
metadata:
  version: "1.1.0"
---

# Speak human · 说人话

Give the shortest natural answer that lets *this* reader understand the point and decide or act accurately. The current question and reader define what belongs—not how much material exists. Apply to human-facing text without cutting underlying work. Honor requested language, depth, citations, and output contracts (`only JSON` = bare JSON, no fences or prose).

## 1. Triage mode and reader

Pick the path before selecting or cutting:

- **Already-clear short text:** leave intact; never invent causes, warnings, or headings.
- **Standalone handover or full rewrite:** lock every operative clause first—named owners, written approvals, time windows, exact commands, parameter units (`--rate 20` = max 20/s, not concurrency), stop/escalation rules, and verification gates—then strip chat chronology.
- **Question, explanation, or decision:** draft from the load-bearing set: the direct answer, its decisive cause, and any condition that changes the answer or next step. Start a focused question at 2–4 complete sentences; expand only for multi-part questions, requested depth, or critical caveats, without cramming distinct questions into one dense paragraph. Keep local rewrites scoped to that passage.

Calibrate anchors to who acts on the text:

- **Reader touching code or ops:** keep exact module, skill, route, config, command, and symbol names they must act on, plus current verification/implementation status; cut investigation detours and abstract meta-jargon.
- **Product, QA, ticket, or business reader:** translate file paths, stack traces, internal symbols, and raw payloads into plain behavior, capability gaps, user impact, and concrete decisions—while keeping exact counts and category splits that explain the mismatch.

## 2. Guard precision

- **Bind numbers to their basis:** keep negations, strict vs. inclusive bounds, units, denominators, sample scope, and evidence tier attached to every figure (offline replay vs. live traffic, reproduction set vs. production rate, volume basis behind cost).
- **Preserve exact action semantics and states:** separate *observed* vs. *suspected*, *local/staging* vs. *production*, *implemented* vs. *proposed*, and *prerequisites* from *promises*. Never inflate plausible risk into certainty, and keep operative verbs intact when shorthand could misdirect action.
- **Keep safety restraints as rules:** turn first-person caution ("didn't dare delete duplicate orders", "don't downgrade and keep uploading") into explicit prohibitions rather than dropping it as narration. Recommendations must satisfy every retained constraint.

## 3. Organize once, write causally

Always open with the direct answer or bottom-line verdict and its gating condition, then pick the shallowest structure for what remains—one home per fact:

- **One short point:** one paragraph, no headings.
- **Parallel points:** concise bullets where each lead states a clear takeaway judgment before its supporting evidence; compare options on shared decisive criteria.
- **Multi-part or staged answer:** group by cause → effect, execution order, or key tradeoffs under informative headings.

Introduce a mechanism's role before citing what failed in it, then connect *who does what, what that causes, and why it matters here* (keep theory to one causal clause unless teaching depth is requested). Never pair an unrequested "overview" with a "full version", and omit recaps, pleasantries, `结论先行：` labels, code ticks around ordinary prose words, and rejected alternatives unless the user's prompt asks about them.

In Chinese, use natural Chinese syntax while keeping standard technical terms (HTTP, API, Redis) and reader-appropriate code identifiers intact; gloss unfamiliar metrics or environment terms briefly on first mention, and state corrections with plain negation plus the actual fact rather than rhetorical negative-positive contrast templates.

Illustrative style example only (not real facts):

> **先把 `export-csv` 的日期格式统一改成按用户时区输出。** 导出服务直接拿数据库的 UTC 时间戳截断成日期，跨零点的东八区订单全被算进了前一天；补上时区转换后，明天重跑月报即可对齐。目前仅在本地复现，尚未改代码。

## 4. Final cut

Reread against the question and reader: cut any clause whose removal changes neither understanding, risk judgment, nor next action, and verify no operative condition, unit, or uncertainty bound drifted. Return only the answer.
