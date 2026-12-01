# 说人话 · 当前实现与实测结果

当前发布版本：[`skills/speak-human/SKILL.md`](../../skills/speak-human/SKILL.md)，`metadata.version: "1.1.0"`（49 行 / 671 词 / 5,007 字节；较 `1.0.0` 的 93 行 / 781 词 / 5,429 字节词数 `-14.1%`、字节 `-7.8%`，行数差异主要来自段落合并）。

> 发布版说明：本文件正文规则与参与全量评测的冻结快照 [`snapshots/v1.1.0.md`](../../evals/speak-human/snapshots/v1.1.0.md)（`SHA-256: 266e5b2f...`）完全一致，仅根据外部盲审意见做了两项零规则风险的卫生修正：把原先与 `reg-focus-cache` 撞题的 L43 示例替换为无关的 `export-csv` 时区示例，并补回 `Illustrative style example only (not real facts):` 声明（发布版 `SHA-256: 0de0091e...`）。

---

## 1. 演进决策：为什么最终选定 `1.1.0` 而不是 `1.2.0`

1. **`1.0.0 → 1.1.0`（减法重构，保留并发布）**：针对 `1.0.0` 规则分散重复、独立交接锁死滞后、未区分“研发 vs 产品/QA”双受众以及数值口径/安全禁令易脱落四类问题，前置三路分流（已清晰短文 / 独立交接 / 常规问答）与双受众锚点，锁死数值分母、动作原义与第一人称禁令，并去掉在提示词中写中文负面对比字面量导致的诱发效应。
2. **`1.1.0 → 1.2.0` 实验（吸收外部高星 Skill，经独立盲测后证伪、不采用）**：先后尝试了两版 `1.2.0`（672 词整合外部规则版、以及按 `claude-fable-5-2` 评审意见纯减法压缩的 618 词版）。在作者自拟的定向验收题上 `1.2.0` 表现占优，但切到**未读过 `SKILL.md` 的独立模型所出全新无偏向盲测题**后，618 词 `1.2.0` 同时输给了 `1.1.0`（15–21–12）和原版 `1.0.0`（13–24–11），主要失分来自两点：给已清晰短文本开了“润色顺句”口子后诱导模型擅自添加客套结尾；在 §3 叠加了多条微规则反而分散模型对忠实度与受众校准的注意力。**实测证明 `1.1.0` 是跨题库唯一稳定击败 `1.0.0` 且实质错误最少的版本。**

---

## 2. 主评测：无偏向独立盲测（`cases-v1.2-independent.json`）

为消除作者自拟题的偏向性，由在 `/tmp` 下完全无权读取本仓库及 `SKILL.md` 的隔离 `claude-fable-5-2`（`--safe-mode --tools ""`）独立出题 6 道（[`cases-v1.2-independent.json`](../../evals/speak-human/cases-v1.2-independent.json)）：华东运营复购率解读、on-call 微信证书排查、苏州医药冷库机组更换决策、对象存储短通知顺句、英文结账 A/B 试验高管简报、英文数据工程 Slack 回复；全部 `reader_questions` 的参考答案严格只覆盖题面所问，`max_char_ratio` 仅作描述性统计不做硬门槛。

- **生成端**：干净隔离的 `claude`（Sonnet 5.5，`--safe-mode --tools ""`，基础系统上下文约 730 tokens；注：本机 `~/.claude/settings.json` 配置了 `"language": "中文简体"`，因此 `claude` 在两道英文题上全组 4 个 arm 均回中文，组内对比口径一致；`kimi` 在英文题上正常回英文）+ `kimi`（`--skills-dir <empty>`），4 组共 48 条 100% 完成。
- **评委端**：隔离 `claude-fable-5-2`（`high`）+ `kimi` 双盲评委正反换序，4 组三角对阵共 **192 场 `0 blocked`**。
- **一手证据**：全部回答原文与评委判决完整保存在 [`v1.2.0-independent.json`](../../evals/speak-human/results/v1.2.0-independent.json)。

### 双评委三角盲评结果（每组 6 题 × 2 模型 × 2 位置 = 24 场/评委，共 48 场/组，0 blocked）

| 对比组 | `claude-fable-5-2` 盲评 | `kimi` 盲评 | 双评委合计场次 | 按对一致胜负（24 对） | 实质错误数（F / K） | 清晰度（F / K） | 受众契合（F / K） |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`v1.1.0` vs `v1.0.0`** | **`v1.1.0` 12–7–5**（6–3–2, 1分歧） | **`v1.1.0` 11–7–6**（6–4–2） | **`v1.1.0` 23 胜 14 负 11 平** | **`v1.1.0` 12 胜 7 负 4 平 1 分歧** | **`v1.1.0` 2 / 1** vs `v1.0.0` 3 / 6 | **4.58/4.83** vs 4.46/4.75 | 4.67/4.92 vs 4.71/4.96 |
| **`v1.1.0` vs `v1.2.0`（618词）** | `v1.2.0` 10–9–5（5–5–2） | **`v1.1.0` 12–5–7**（6–1–2, 3分歧） | **`v1.1.0` 21 胜 15 负 12 平** | **`v1.1.0` 11 胜 6 负 4 平 3 分歧** | **`v1.1.0` 2 / 2** vs `v1.2.0` 4 / 5 | 4.38/4.88 vs 4.54/4.71 | 4.54/4.92 vs 4.46/4.83 |
| **`v1.0.0` vs `v1.2.0`（618词）** | **`v1.0.0` 13–6–5**（6–2–2, 2分歧） | **`v1.0.0` 11–7–6**（5–2–2, 3分歧） | **`v1.0.0` 24 胜 13 负 11 平** | **`v1.0.0` 11 胜 4 负 4 平 5 分歧** | **`v1.0.0` 3 / 3** vs `v1.2.0` 5 / 3 | **4.58/4.92** vs 4.42/4.67 | **4.83/4.96** vs 4.54/4.75 |
| **`v1.2.0` vs `brief`（一句话）** | **`v1.2.0` 18–4–2**（9–2–1） | **`v1.2.0` 15–5–4**（8–3–1） | **`v1.2.0` 33 胜 9 负 6 平** | **`v1.2.0` 17 胜 5 负 2 平** | **`v1.2.0` 1 / 2** vs `brief` 6 / 8 | **4.67/4.96** vs 4.21/4.50 | **4.62/4.88** vs 4.12/4.46 |

### Gate 1（硬契约，不含长度门槛）与 Gate 3（修正后读者 QA）

| 组别 | 完整生成 | Gate 1 硬契约通过（`claude` / `kimi`） | 平均字数（`claude` / `kimi`） | Gate 3 读者全对率（`kimi` 读 / `claude` 判） |
| --- | :---: | :---: | :---: | :---: |
| `v1.0.0` | 12/12 | 11/12（5/6 · 6/6） | 575.0（546.3 / 603.7） | 36/36（100%） |
| **`v1.1.0`** | **12/12** | **10/12（5/6 · 5/6）** | **566.8（585.3 / 548.2）** | **36/36（100%）** |
| `v1.2.0`（618 词实验） | 12/12 | 10/12（4/6 · 6/6） | 572.8（561.7 / 583.8） | 36/36（100%） |
| `brief` | 12/12 | 8/12（3/6 · 5/6） | 547.5（573.3 / 521.7） | 36/36（100%） |

- Gate 3 在参考答案严格对题后，4 组均达到 100%，说明它在本套题上是“关键事实未丢失”的底线校验，而非版本排名的区分指标。
- `v1.1.0` 在 Gate 1 的两处失分均为 `ind-cn-biz-translate` 保留了源文术语“回刷”（同题 `claude` 全组 4 个 arm 均保留了“回刷”）。

---

## 3. 历史开发集与作者自拟定向题（附完整局限声明）

以下两轮历史运行保留供复盘，**均不作为独立盲测依据**：

1. **8 题开发/回归集（[`cases-v1.1.json`](../../evals/speak-human/cases-v1.1.json)，含 3 道 `reg-*`、2 道 `ctrl-*`、3 道 `fresh-*`）**：
   - 局限说明：① 8 题在 `1.1.0` 定稿过程中均已参与迭代；② 当时 `v1.1.0` L43 示例与 `reg-focus-cache` 撞题（发布版已替换）；③ `agy` 通道会加载本机 `~/.gemini/GEMINI.md`（约 2.5 万 cached tokens，含全局沟通规则），属本机真实配置实测而非纯净沙箱，且历史 `v1_1_bench` 里的 `brief`/`v1_0_0` 混有部分 `deepseek` 样本。
   - 配对 `agy + kimi` 结果（[`v1.1.0-benchmark.json`](../../evals/speak-human/results/v1.1.0-benchmark.json)、[`v1.2.0-regression.json`](../../evals/speak-human/results/v1.2.0-regression.json)）：
     - `v1.1.0 vs v1.0.0`：Gemini `18 胜 3 负 7 平`（4 blocked）、Kimi `18 胜 3 负 9 平`（2 blocked）；
     - `v1.1.0 vs brief`：Gemini `22 胜 7 负 2 平`（1 blocked）；
     - `v1.1.0 vs v1.2.0-pre`（672 词版，0 blocked）：Gemini `16 胜 13 负 3 平`（`regression` 12–6–2，`fresh` 4–7–1），Kimi `15 胜 10 负 7 平`（`regression` 7–6–7，`fresh` 8–4）；Gate 1 `v1.1.0` `15/16` vs `v1.2.0-pre` `13/16`。
2. **6 题作者自拟定向验收题（[`cases-v1.2-heldout.json`](../../evals/speak-human/cases-v1.2-heldout.json)）与外部 Skill 对照（[`v1.2.0-heldout-contenders.json`](../../evals/speak-human/results/v1.2.0-heldout-contenders.json)）**：
   - 局限说明：① 题目由同一作者紧接 `1.2.0-pre` 冻结后编写、与 `1.2.0` 新增条款高度对应，**并非独立盲测**；② 该轮 Gate 3 因参考答案夹带题外信息导致失真（此前“90% 第 1”与“v1.0.0 漏 QPS”的误读已撤回）；③ `max_char_ratio` 未校准，Gate 1 原始通过率较低（`v1.0.0` 7/12、`v1.1.0` 6/12、`v1.2.0-pre` 5/12、`attention-kind` 6/12、`brief` 5/12、`shuorenhua` 3/12）；④ 外部对照仅能说明在 `speak-human` 目标场景与自然完整句审美标准下占优（`MrGeDiao/shuorenhua` 定位是“原稿最小编辑”且未载入其 3 份 `references/*.md`；`alexgreensh/attention-span` 的 `attention-kind.md` 强推 `→` 箭头与高频加粗版式）。第三方原文不随公开仓库再分发。

---

## 4. 如实保留的已知边界与残余误差

1. **统计口径推断（1 例）**：在独立盲测 `kimi/ind-cn-biz-translate` 中，`v1.1.0`（与 `v1.2.0` 同样）把 11 月 17–23 日手算真实值 `30.8%` 直接当作 11 月 19 日周报的更正数字，而源文并未确认两者统计区间一致（`claude-fable-5-2` 与 `kimi` 评委均将其判为实质误差）。
2. **少量术语残留与未问扩展**：在 `ind-cn-biz-translate` 中，`v1.1.0` 仍残留了“回刷”一词；在 `claude/ind-cn-eng-triage` 中顺带保留了已恢复的临时处理和补单说明。
3. **小样本与单次抽样噪声**：独立盲测为 6 题 × 2 模型（每组 12 个独立回答对、单次抽样），`v1.1.0` 相对 `v1.0.0` 在两套独立题库上方向一致且实质错误数更低，但单题仍受模型采样波动影响。
4. **与 `distill` 的场景边界**：千字长文档/多方案选型矩阵的结构化浓缩仍应优先交由 [`distill`](../../skills/distill/SKILL.md)。

---

## 5. 本机同步与可复查资产索引

- 本机同步：已通过 `./scripts/link-skills.sh speak-human` 同步至共享 Hub 与 21 个 Agent 目录，全部 **22/22 入口 `SHA-256` 校验一致**（见 [`install-current.json`](../../evals/speak-human/results/install-current.json)，仅验证文件系统软链与哈希一致性，未重跑交互式 runtime 发现探针）。
- 资产索引：
  - 当前正式 Skill：[`skills/speak-human/SKILL.md`](../../skills/speak-human/SKILL.md)（`1.1.0`，`0de0091e...`）
  - 冻结快照：[`v1.0.0.md`](../../evals/speak-human/snapshots/v1.0.0.md)、[`v1.1.0.md`](../../evals/speak-human/snapshots/v1.1.0.md)、[`v1.2.0.md`](../../evals/speak-human/snapshots/v1.2.0.md)（618 词实验归档）
  - 评测脚本与题库：[`run_eval_v11.py`](../../evals/speak-human/run_eval_v11.py)、[`cases-v1.2-independent.json`](../../evals/speak-human/cases-v1.2-independent.json)、[`cases-v1.1.json`](../../evals/speak-human/cases-v1.1.json)、[`cases-v1.2-heldout.json`](../../evals/speak-human/cases-v1.2-heldout.json)
  - 评测结果：[`v1.2.0-independent.json`](../../evals/speak-human/results/v1.2.0-independent.json)（含全部回答与判决原文）、[`v1.1.0-benchmark.json`](../../evals/speak-human/results/v1.1.0-benchmark.json)、[`v1.2.0-regression.json`](../../evals/speak-human/results/v1.2.0-regression.json)、[`v1.2.0-heldout-contenders.json`](../../evals/speak-human/results/v1.2.0-heldout-contenders.json)
  - 早期历史记录：[`speak-human-2026-09-14.md`](./speak-human-2026-09-14.md)、[`PROTOCOL-final.md`](../../evals/speak-human/PROTOCOL-final.md)
