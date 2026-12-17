# PhD Statement of Purpose — Master Template & Agent Customization Spec

> **用途**：供申请人本人及 AI Agent 在批量定制剩余 20+ 所哲学 PhD 项目的 SoP（及配套 CV Research Interests）时使用。  
> **核心原则**：基于已有 13 份定制版 SoP（Duke, JHU, Northwestern, OSU, Princeton, Stanford, UCLA, UMich, UNC, USC, UT Austin, UChicago, WashU）提炼出的**真实背景、固定叙事骨架、可控兴趣模块与 IF/ELSE 触发规则**。AI Agent 必须先核实目标系所的在职 Faculty，再按本文件规则组装，**严禁脱离申请人真实背景胡编乱造**。

---

## 1. Agent 执行流程（Workflow）

当收到一个目标学校（如 `MIT`, `Rutgers`, `Pitt`, `NYU`, `CMU`, `UC Berkeley` 等）时，按以下 5 步执行：

1. **调研目标系所（Faculty & Department Audit）**
   - 查询目标哲学系**当前在职（Active / Regular / Tenure-track）**的 Faculty 名单及主页/近期论文，**区分并排除已退休（Emeritus）或短期访问学者（Visiting）**作为主要拟跟导师（若列群组可顺带提及极具影响力的 Emeritus，但不要作为唯一核心理由）。
   - 记录系内特色研究机构、Lab、系列讲座或明显的方法论风格（如经验取向 empirical approach、形式化风格 formalism、认知科学交叉等）。
   - 检查项目申请要求：确认标题是否要求特定名称（如 UMich 要求 `Academic Statement of Purpose`）、字数上限、以及是否要求单独的 AI 使用声明。
2. **填写《Faculty 匹配与开关决策卡》**
   - 对照下方「方向标签」判断每个方向在目标系的强度：`STRONG`（核心强项/多位代表学者）、`PRESENT`（有 1–2 位相关学者）、`NONE`（几乎无人做）。
   - 明确列出每个 `{{SLOT_*}}` 触发的条件分支及依据。
3. **按母版与 IF/ELSE 规则生成 `SoP_<School>.md`**
   - 保持固定段落一字不动（除规则明确允许的槽位），确保过渡自然、语法无误。
4. **同步更新 `CV_<School>.md` 的 Research Interests**
   - 按第 6 节规则，使 CV 第 39 行的兴趣顺序与 SoP 第 1 段完全一致。
5. **执行第 7 节质检清单（QA Gate）**
   - 核对总字数（**450–525 words**，确保 1-inch 页边距下刚好一页）、事实准确性、去 AI 味、无语法错误。

---

## 2. 申请人真实画像与硬边界（Ground Truth & Guardrails）

### 可以合法激活的真实兴趣池（仅限以下范围）
- **核心大方向**：Philosophy of Language, Philosophy of Mind（特别是 metasemantics, mental content, perceptual content, content attribution, rule-following, representation/misrepresentation, linguistic vs. non-linguistic thought, physical/cognitive mechanisms, first-person introspection）。
- **核心次方向（按系所匹配度选 2–3 个）**：
  - Metaphysics / Metametaphysics（ontological commitment, fundamentality, metaphysical explanation, deflationism, Aristotelian metaphysics）
  - Epistemology（self-locating belief, rationality；若有相关老师可衔接 formal epistemology / attitude attribution）
  - Philosophical Logic（logical monism vs. pluralism, logical conventionalism, philosophy of computation）
  - Philosophy of Science（scientific realism vs. anti-realism, causal & non-causal explanation）
  - Vagueness（仅当系里有明确做 vagueness 的核心学者时激活）
  - Ancient Philosophy（Plato & Aristotle，尤其是 Aristotelian metaphysics；极少数特定系所如 UChicago 可顺带提及 Aristotelian metaethics）
- **交叉前沿方向**：LLM interpretability（以及在合适系所加上 `and alignment`），哲学切入点为：语言能力与表面理性行为能证明多少心智内容/理解、内在机制解释（mechanistic interpretability）能提供何种额外证据、以及 radical interpretation / content attribution 如何应用于 AI。

### 绝对禁区（Hard Boundaries — 严禁 Agent 编造）
1. **不要编造未提及的哲学子领域**：不要声称对伦理学/政治哲学（规范伦理、社会政治、女权、种族、法律哲学）、美学、欧陆哲学、现象学、中国/东亚哲学、中世纪哲学、宗教哲学有研究计划（注意：本科旁听过政治哲学与 Bodin 仅用于解释跨专业背景，不代表申博方向）。
2. **不要夸大 CS / AI 经历**：不要说申请人上过 LLM/ML/NLP 课程，不要说发表过 AI 论文；技术背景只限于本科计算机基础和 2020 年亚太数学建模大赛（APMCM）二等奖的神经网络预测项目。
3. **不要丢弃核心身份**：无论如何定制，申请人来自 Brandeis M.A.（导师 Eli Hirsch），写作样本是反驳 Hirsch 形而上学紧缩主义（metaphysical deflationism）与宽容原则（interpretive charity）的论文，另一篇论文讨论第一人称代词索引性（indexicality）与理性主体。SoP 第 1 段必须与这两篇论文形成逻辑呼应。
4. **特殊人物关系检查**：
   - **Eli Hirsch 关联**：若目标系有与 Eli Hirsch 长期合作或直接交锋的元本体论（metaontology）学者（如 Stanford 的 Jared Warren；或在核实后的其他直接对话者），可作为强 fit 亮点，但必须核实真实学术关联，不得杜撰。
   - **Cappelen & Dever 检查**：第 3 段明确批评了 Herman Cappelen 和 Josh Dever（如 UT Austin 的 Josh Dever）。批评目标系教授的观点在分析哲学里是**加分项**（说明认真读过其著作），无需删改，但可在第 1 段自然表达对其工作的兴趣。

---

## 3. SoP 母版骨架（Master Template）

> **说明**：以下正文已统一修正旧版 13 篇草稿中零星残留的小笔误（例如 `developed an interest`、`a graduate seminar`、`Katrina Elliott`、`seem relevant`、`Aristotelian`、`especially`、`affected my overall GPA`、`over my final two undergraduate years`）。固定段落请保持原样，只替换 `{{SLOT_*}}`。

```markdown
---
title: Statement of Purpose
author: Zongyuan(Scott) Tang
mainfont: FreeSerif
CJKmainfont: Noto Serif CJK SC
geometry: margin=1in
---

**Areas of Interest:** {{SLOT_1A}} {{SLOT_1C}} {{SLOT_1D}} {{SLOT_1E}}

**Previous Coursework and Experience:** During my M.A. at Brandeis, I was deeply influenced by my advisor, Eli Hirsch. Under his influence I developed an interest in the relationship between meaning, interpretation, and ontological commitment. My M.A. thesis, which is my sample paper, argues against Hirsch’s metaphysical deflationism. I argue that Hirschian deflationism relies on a questionable application of the metasemantic principle of interpretive charity, and that a deflationary move that does not invoke this principle risks circularity.{{SLOT_2A}}

In another paper written for Hirsch’s seminar, I argued against Cappelen and Dever that the indexicality of the first-person pronoun is essentially irreducible for rational agents. I constructed an alternative, indexical-free language whose speakers can mimic rational agency from a third-person perspective, yet such speakers fail to satisfy the conditions for genuine rational agency.

Beyond my work with Hirsch, I took Peter Epstein’s course on mental content, a graduate seminar on intentionalist and direct realist accounts of perceptual content, as well as several classes with Katrina Elliott on causation, explanation, and scientific realism.

Although I have not taken coursework directly on LLM interpretability, {{SLOT_2B}} In 2020, I won Second Prize in the Asia and Pacific Mathematical Contest in Modeling, for which I implemented a neural network with a grey prediction model to predict U.S. presidential election outcomes from economic data.

**On B.A. in Japanese:** My formal undergraduate coursework was irrelevant to philosophy, as my university had no philosophy department or faculty. However, I audited several philosophy-related courses, including two semesters of Introduction to Political Philosophy and a seminar on Bodin's *On Sovereignty* at Peking University. I also studied Ancient Greek for a year. During my undergraduate years, my philosophical interests centered on Plato and Aristotle.{{SLOT_3A}}

I was compelled to major in Japanese due to family reasons, despite having no personal interest in the subject. This made my first year of undergrad studies pretty hard, which affected my overall GPA. Nevertheless, I got a GPA of 3.87/4.0 over my final two undergraduate years.
```

> **YAML Frontmatter 备注**：
> - 若学校明确要求标题为 `Academic Statement of Purpose`（如 UMich）或要求副标题注明项目名，将 `title` 改为 `"Academic Statement of Purpose"` 并加上 `subtitle: <School> - Philosophy Ph.D. program`。
> - 第 1 段内部顺序允许微调：若目标系最强的亮点是 **AI / LLM 与语言心智的直接结合**（如 UNC），可将 `{{SLOT_1D}}` 提前到 `{{SLOT_1C}}` 之前，并用 `Based on these questions, ...` 衔接。

---

## 4. 逐槽位条件逻辑规则（IF / ELSE Decision Rules）

### `{{SLOT_1A}}`（核心研究兴趣主句 + `{{SLOT_1B}}` 机制措辞）

先确定 `{{SLOT_1B}}`：
- **IF** 目标系有明显的认知科学 / 心理学 / 经验心智哲学取向（如 JHU, OSU, WashU, Rutgers CogSci, CMU, Pitt 等）：
  `{{SLOT_1B}}` = `physical or cognitive mechanisms`
- **ELSE**（纯分析 M&E / 传统语言心智系所）：
  `{{SLOT_1B}}` = `physical mechanisms`

再按优先级选择 `{{SLOT_1A}}`（五选一）：

1. **BRANCH 1A-WeakMind（系里几乎没有 Philosophy of Mind，但 Language + Metametaphysics + Epistemology 很强，参考 UMich）**
   - **条件**：`Phil_of_Mind == NONE` AND (`Phil_of_Language == STRONG` OR `Metametaphysics == STRONG`) AND `Epistemology >= PRESENT`
   - **文本**（注意：选此分支时，`{{SLOT_1C}}` 已融入本句，**不要重复写 `{{SLOT_1C}}`**）：
     > My primary interests lie in the philosophy of language, metametaphysics, and epistemology. Specifically, I am interested in what warrants attributions of linguistic meaning and mental content, {{OPTIONAL: "vagueness, " IF Vagueness_Faculty == PRESENT}} ontological commitment and metaphysical explanation, and questions surrounding self-locating belief and rationality.

2. **BRANCH 1A-RuleFollowing（系里有鲜明的维特根斯坦/塞拉斯/布兰顿/规则遵循/表征与误表征传统，参考 UChicago，以及潜在的 Pitt 等）**
   - **条件**：`Rule_Following_Or_Wittgenstein_Sellars == STRONG`
   - **文本**：
     > My primary interests are in the philosophy of language and mind, particularly the nature of meaning, rule following, and mental content. Specifically, I am interested in what warrants attributing meaning, representations, and misrepresentations, and how such attributions relate to both {{SLOT_1B}} and first-person introspection.

3. **BRANCH 1A-CogSciMind（系里以心智哲学、认知科学、心理学/非语言思维为核心，参考 WashU）**
   - **条件**：`Phil_of_Mind_CogSci == STRONG` AND `Non_Linguistic_Thought_Or_Psychology == STRONG` AND `Metasemantics <= PRESENT`
   - **文本**：
     > My primary interests are in the philosophy of mind and language, esp. what grounds the content of linguistic and non-linguistic thoughts, what warrants attributing them, and how both accounts relate to {{SLOT_1B}} and first-person introspection.

4. **BRANCH 1A-Perceptual（系里有强知觉哲学 / Philosophy of Perception 学者，参考 Duke, JHU）**
   - **条件**：`Perception_Faculty == STRONG`
   - **排序规则**：若心智/认知神经科学强于语言哲学（如 Duke），写 `philosophy of mind and language`；否则（如 JHU）写 `philosophy of language and mind`。
   - **文本**：
     > My primary interests are in the philosophy of [language and mind / mind and language], particularly metasemantics, mental content, and perceptual content, esp. what grounds meaning and mental content, what warrants attributing them, and how both accounts relate to {{SLOT_1B}} and first-person introspection.

5. **BRANCH 1A-Default（标准核心版 — 适用于绝大多数分析哲学强系，参考 Princeton, Stanford, UCLA, UNC, USC, UT Austin, Northwestern, OSU）**
   - **条件**：其他所有情况。
   - **文本**：
     > My primary interests are in the philosophy of language and mind, particularly metasemantics and mental content, esp. what grounds meaning and mental content, what warrants attributing them, and how both accounts relate to {{SLOT_1B}} and first-person introspection.

---

### `{{SLOT_1C}}`（次要兴趣模块组合）

> **组合原则**：从下方 4 类候选模块中**最多选择 2 个大类**（极端全能强系如 Stanford 最多 3 个），切忌把所有兴趣堆上去显得发散。按目标系强弱排序（最强者放前），用 `I also have a strong interest in [A], as well as [B].`（若 3 项则 `[A], [B], and [C].`）自然连接。

#### 模块 M：Metaphysics / Metametaphysics（几乎必选，按系所细化变体）
- **IF** `Phil_of_Science == STRONG`（如 Duke, WashU, Pitt HPS 等）：
  > `metaphysics and philosophy of science, esp. ontological commitment, scientific realism vs. anti-realism, and causal and non-causal explanation`
- **ELSE IF** `Ground_Fundamentality_Faculty == STRONG`（系里有明确做 grounding / fundamentality / metaphysical explanation 的学者，如 Princeton, Stanford, USC, UT Austin, JHU, MIT, NYU, Rutgers 等）：
  > `metaphysics, esp. ontological commitment, fundamentality, and metaphysical explanation`
- **ELSE IF** `Metaphysics_General == STRONG`（有较强形而上学/元形而上学，但不必单列 fundamentality，如 OSU, UNC）：
  > `metaphysics, esp. ontological commitment and metaphysical explanation`
- **ELSE IF** `Metametaphysics_Only == PRESENT` AND `General_Metaphysics <= PRESENT`（如 UCLA, Northwestern）：
  - 有本体论承诺相关学者（UCLA）：`metametaphysics, esp. ontological commitment`
  - 仅点到为止（Northwestern）：`metametaphysics`
- **ELSE IF** `Aristotelian_Metaphysics == STRONG` AND `Analytic_Metaphysics_Grounding <= PRESENT`（如 UChicago）：
  > `metaphysics, esp. ontological commitment and Aristotelian metaphysics`

#### 模块 E：Epistemology（有条件加入）
- **IF** `Epistemology == STRONG`（尤其是 formal epistemology, decision theory, self-locating belief, rationality, testimony/social epistemology 等，如 Princeton, Stanford, UNC, USC, UT Austin, Northwestern, UMich, MIT, NYU, Rutgers, Cornell 等）：
  > `epistemology, esp. issues around self-locating belief and rationality`
- **ELSE**：**不加**（如 Duke, JHU, OSU, UCLA, UChicago, WashU）。

#### 模块 L：Philosophical Logic（有条件加入）
- **IF** `Phil_of_Computation_Faculty == STRONG`（如 UCLA 的 Rescorla/Walsh，或 CMU 等计算逻辑强系）：
  > `philosophical logic, particularly the philosophy of computation`
- **ELSE IF** `Logical_Pluralism_Or_Conventionalism_Faculty == STRONG`（如 OSU, Stanford, UChicago, Notre Dame, UConn 等逻辑多元论/约定论/哲学逻辑强系）：
  > `philosophical logic, particularly logical monism vs. pluralism`
- **ELSE IF** `Logic_General == PRESENT`（系里有哲学逻辑方向但无上述细分强项，如 JHU）：
  > `philosophical logic`
- **ELSE**：**不加**。

#### 模块 S：Philosophy of Science（单独触发说明）
- 通常已合并在「模块 M 的第一分支」中（`metaphysics and philosophy of science, esp. ontological commitment, scientific realism vs. anti-realism, and causal and non-causal explanation`）。仅当系里 Philosophy of Science / Cognitive Science 是核心支柱时激活；否则不要硬加。

---

### `{{SLOT_1D}}`（LLM / AI 兴趣模块）

> **核心判断 1：`interpretability and alignment` vs. 仅 `interpretability`**
> - **IF** 目标系的相关 AI/心智/计算学者**侧重于神经网络表征、认知模型、形式语义或计算哲学**，而非 AI safety/alignment/normative AI ethics（如 Stanford 的 Rosa Cao / Thomas Icard、UCLA 的 Rescorla、Northwestern）：**去掉 `and alignment`**，只写 `the interpretability of LLMs`！
> - **ELSE**（系里有 AI alignment / AI ethics & rationality 学者，或系里没有细分 AI 方向只是顺带表达宽泛兴趣）：保留 `the interpretability and alignment of LLMs`。

> **核心判断 2：具体句式（五选一）**

1. **BRANCH 1D-RadicalInterp（系里有学者直接用 radical interpretation / content attribution 研究 AI，参考 UNC）**
   - **条件**：`Faculty_AI_Radical_Interpretation == STRONG`
   - **文本**（建议置于 `{{SLOT_1C}}` 之前）：
     > Based on these questions, I am also interested in the interpretability and alignment of LLMs, specifically how principles of radical interpretation and content attribution bear on AI.

2. **BRANCH 1D-MechInterp（系里有强 AI + 语言/认识论，且想把 AI 紧紧扣回“归属意义与理性”，参考 UMich）**
   - **条件**：`Faculty_AI_Phil == STRONG` AND 希望在第 1 段直接展开哲学问题（选此分支时，`{{SLOT_2B}}` 必须用**精简版**，避免重复！）
   - **文本**：
     > I am also interested in the interpretability and alignment of LLMs, particularly what mechanistic interpretability reveals about when we are warranted in attributing meaning, representation, and rationality to artificial systems.

3. **BRANCH 1D-NoAI-Bridge（系里几乎没有专门做 LLM/AI 的老师，参考 UChicago）**
   - **条件**：`Faculty_AI_LLM == NONE`
   - **文本**（用“研究 LLM 反哺人类语言与心智”来打消传统哲学系的顾虑）：
     > I hope to pursue these interests along with the interpretability and alignment of LLMs. I believe that investigating the interpretation of LLMs can shed light on how to interpret human language and thought on the one hand, while contributing to our ability to understand and align these models on the other.

4. **BRANCH 1D-InterpOnly（纯表征/计算/认知路线，不提 alignment，参考 Stanford, UCLA, Northwestern）**
   - **条件**：系里相关老师偏向神经网络表征、认知科学、计算哲学，不偏 AI 对齐/伦理
   - **文本**：
     > I have an additional interest in the interpretability of LLMs.  
     > *(若前一句刚提了 philosophy of computation，可用 `Relatedly, I have an additional interest in the interpretability of LLMs.`)*

5. **BRANCH 1D-Default（标准版，参考 Duke, JHU, OSU, Princeton, USC, UT Austin, WashU）**
   - **文本（二选一）**：
     - 整合度高：`I hope to pursue these interests along with the interpretability and alignment of LLMs.`
     - 补充姿态（若系里以传统 M&E 为主、AI 是锦上添花）：`I have an additional interest in the interpretability and alignment of LLMs.`

---

### `{{SLOT_1E}}`（School Fit 结尾句）

根据调研到的目标系所特征，选择以下 4 种策略之一（**切忌堆砌空话，必须精准且有信息量**）：

1. **策略 A：1–2 位核心精准匹配导师 + 宽泛系所群组（最推荐，参考 Princeton, Stanford, UNC, UT Austin, Northwestern）**
   - **条件**：查到 1–2 位在职学者与申请人核心议题（metasemantics, mental content, metaontology, self-locating belief/first-person, grounding, philosophical foundations of AI 等）有**直接且具体的重合**。
   - **模板**：
     > `<School>` is an ideal place to pursue these interests because of its strength across `<Area 1>`, `<Area 2>`, and `<Area 3>`: I am especially drawn to `<Prof A>`’s work on `<specific topic A>` and `<Prof B>`’s work on `<specific topic B>`. More broadly, `<School>`’s strong faculty working on `<broader topics>` makes it an optimal environment for my doctoral training.
   - **特别加分项**：若确认某位学者与 Eli Hirsch 有直接合作/元本体论脉络（如 Jared Warren），可用 `First, ... Second, ...` 结构突出这一学术传承。

2. **策略 B：明星方向群组点名（3–6 位，参考 UCLA）**
   - **条件**：目标系在语言哲学/心智哲学/计算逻辑上有一整个标志性学者集群，且每位都与第 1 段所述兴趣高度契合，不适合只挑 1–2 人。
   - **模板**：
     > `<School>` is an ideal place for me to pursue these questions, given the work of `<Prof 1>`, `<Prof 2>`, `<Prof 3>`, `<Prof 4>`, and `<Prof 5>`.

3. **策略 C：系所方法论风格 / 特色研究中心（不强行点名，参考 Duke, JHU, OSU, UMich, USC, WashU）**
   - **条件**：系里强项非常明显且分布均匀，或者申请人有鲜明的方法论共鸣（如经验取向、形式化风格、跨认知科学、特定 Lab/Series），但暂时没有单一到非点名不可的导师。
   - **可用子模板**：
     - **经验取向（Empirical Mind/Lang/CogSci，参考 JHU, WashU）**：
       > `<School>` is an ideal place for me, given its strong faculty in `<areas>`. In particular, I share a commitment to taking an empirical approach to questions `<in mind, language, and perception / traditionally treated as a priori>`.
     - **研究中心/学术社群（参考 USC）**：
       > `<School>` is an ideal place for me, given its exceptional strength across `<areas>`, alongside communities such as `<Lab / Center / Reading Group Name>`.
     - **形式化与方法论（参考 OSU）**：
       > `<School>` is an ideal place for me, as it combines strong faculty covering my core interests with a rigorous formal and methodological orientation. *(注：用书面自然表达，避免过于口语化)*

4. **策略 D：保留留白（仅极端情况，参考 UChicago）**
   - **条件**：系里风格独特且已有 `1D-NoAI-Bridge` 充当强收束，且学校不强调在 SoP 中点名导师。一般情况下**优先使用策略 A、B 或 C**。

---

### `{{SLOT_2A}}`（第 2 段末尾：Eli Hirsch 发展心理学延伸句）

- **IF** `CogSci_DevPsych_EmpiricalMind == STRONG`（目标系有很强的认知科学、发展心理学交叉、或经验取向心智哲学，如 WashU，或有专门研究 concepts / object individuation / cognitive development 的学者）：
  > ` In doctoral study, I hope to connect this conclusion to Hirsch's earlier work on developmental psychology and infant object individuation.`
- **ELSE**：**留空（不加）**。

---

### `{{SLOT_2B}}`（第 5 段：LLM 哲学桥梁句开关）

> **目的**：避免第 1 段与第 5 段重复，同时将全文精准控制在 1 页（450–525 words）。

- **IF** 第 1 段**没有**展开解释 LLM 与心智内容/理性归属的哲学联系（即 `SLOT_1D` 选了 `Default` 或 `InterpOnly`），**AND** 当前总字数预计 **≤ 500 words**：
  - 使用**完整桥梁版**：
    > `my previous projects seem relevant: How much linguistic competence and apparently rational behavior can establish about a system’s mental content or understanding, and what further evidence an account of its internal mechanisms might provide? In addition, I had some background in computer science during my undergraduate studies.`
- **ELSE**（第 1 段已经用 `1D-MechInterp` / `1D-RadicalInterp` / `1D-NoAI-Bridge` 讲清了桥梁，**OR** 第 1 段点名较多导致总字数偏长）：
  - 使用**精简版**：
    > `I had some background in computer science during my undergraduate studies.`

---

### `{{SLOT_3A}}`（第 6 段末尾：亚里士多德兴趣开关）

- **IF** `Ancient_Philosophy == STRONG` AND `Neo_Aristotelian_Metaethics == STRONG`（极少数具有浓厚新亚里士多德伦理/元伦理传统的系所，如 UChicago）：
  > ` I still have a sustained interest in Aristotelian metaphysics and metaethics.`
- **ELSE IF** `Ancient_Aristotle == VERY_STRONG`（系里古代哲学/亚里士多德研究极为突出，如 JHU 等）：
  > ` I still have a sustained interest in Aristotle, especially Aristotelian metaphysics.`
- **ELSE IF** `Ancient_Philosophy >= PRESENT`（系里有正常配置的古代哲学/亚里士多德在职老师，绝大多数综合强系如 Duke, Northwestern, Princeton, Stanford, UCLA, UMich, UNC, USC, UT Austin）：
  > ` I still have a sustained interest in Aristotelian metaphysics.`
- **ELSE**（系里古代哲学很弱/无亚里士多德方向，或系所明显偏向认知科学/形式哲学，如 OSU, WashU, CMU 等）：
  - **留空（不加）**。

---

## 5. 已有 13 所学校校准对照表（Few-Shot Reference）

AI Agent 在做决策前，可对照下表校准颗粒度与风格：

| 学校 | SLOT_1A | SLOT_1B | SLOT_1C (次方向) | SLOT_1D (LLM) | SLOT_1E (School Fit) | SLOT_2A (DevPsych) | SLOT_2B (P5桥梁) | SLOT_3A (Aristotle) | 总字数 |
|---|---|---|---|---|---|---|---|---|---|
| **Duke** | Mind+Lang+Percept | physical | Met + PhilSci | Interp+Align | 泛述强项 (Mind/CogNeuro/PhilSci) | 否 | 完整 | Arist. metaphysics | 478 |
| **JHU** | Lang+Mind+Percept | physical or cog | Met(Full) + Logic | Interp+Align | 强项 + Empirical approach | 否 | 完整 | Aristotle, esp. Arist. met | 495 |
| **Northwestern** | Default | physical | Epist + Metamet | **Interp only** | 2名核心导师 (van Elswyk, Goldberg) | 否 | 精简 | Arist. metaphysics | 457 |
| **OSU** | Default | physical or cog | Met(Short) + Logic(Plur) | Interp+Align | 覆盖全面 + Formalism & methodology | 否 | 完整 | **省略** | 500 |
| **Princeton** | Default | physical | Met(Full) + Epist | Interp+Align | 1名核心 (Builes) + LLM集群 | 否 | 精简 | Arist. metaphysics | 485 |
| **Stanford** | Default | physical | Met(Full) + Epist + Logic(Plur) | **Interp only** | 1名核心 (Warren+Hirsch) + 5人群组 | 否 | 精简 | Arist. metaphysics | 525 |
| **UCLA** | Default | physical | Logic(Comp) + Metamet(OC) | **Interp only** | 6人集群名单 | 否 | 精简 | Arist. metaphysics | 446 |
| **UMich** | WeakMind+Vague | (融入1A) | (融入1A) | MechInterp | 泛述强项 (Metamet/Lang/Epist/AI) | 否 | 完整 | Arist. metaphysics | 478 |
| **UNC** | Default | physical | Met(Short) + Epist | RadicalInterp (前置) | 2名核心 (Hofweber, Herrmann) + 群组 | 否 | 完整 | Arist. metaphysics | 515 |
| **USC** | Default | physical | Met(Full) + Epist | Interp+Align | 强项 + Meaning Lab / Mind & Lang Series | 否 | 精简 | Arist. metaphysics | 457 |
| **UT Austin** | Default | physical | Met(Full) + Epist | Interp+Align | 2名核心 (Dever, Litland) + 群组 | 否 | 完整 | Arist. metaphysics | 517 |
| **UChicago** | RuleFollowing | physical | Met(Arist) + Logic(Plur) | NoAI-Bridge | (由1D双向桥梁收束) | 否 | 完整 | Arist. met & metaethics | 503 |
| **WashU** | CogSciMind | physical | Met + PhilSci | Interp+Align | Mind/CogSci/Psych + Empirical approach | **是** | 精简 | **省略** | 470 |

---

## 6. CV Research Interests 同步规则

生成 `SoP_<School>.md` 后，同步检查/生成 `CV_<School>.md`（以 `CV_PhD.md` 为底版），**只改动 `# Research Interests` 一行（第 39 行）**，使其与 SoP 第 1 段完全一致：

- **默认**：`Philosophy of language, philosophy of mind, metaphysics, epistemology, and LLM interpretability and alignment.`
- **调整规则**：
  1. **Mind 在前**（如 Duke, WashU）：开头改为 `Philosophy of mind and language, ...`
  2. **无 Mind**（如 UMich）：删除 `philosophy of mind,`
  3. **次方向同步**：仅保留 `SLOT_1C` 激活的方向（`metaphysics`, `epistemology`, `philosophical logic`, `philosophy of science`），且顺序与 SoP 第 1 段一致。
  4. **AI 后缀同步**：若 `SLOT_1D` 选了 `InterpOnly`，结尾必须改为 `and LLM interpretability.`（去掉 `and alignment`）；否则保留 `and LLM interpretability and alignment.`。

---

## 7. Agent 输出格式与质检清单（Output & QA Checklist）

### 输出格式要求
每次为一所新学校生成文书前，Agent 需先输出一份简短的**《决策卡》**，再写出最终的 `SoP_<School>.md`：

```markdown
### <School> 匹配调研与决策卡
- **拟匹配在职 Faculty（已核实在职状态）**：
  - Prof. X（职称，核心方向，与申请人的具体衔接点）
  - Prof. Y（...）
- **系所特征标签**：Mind=[...], Lang=[...], Percept=[...], CogSci=[...], Met=[...], Epist=[...], Logic=[...], PhilSci=[...], AI=[...], Ancient=[...]
- **触发分支**：
  - SLOT_1A: ... | SLOT_1B: ... | SLOT_1C: ... | SLOT_1D: ... | SLOT_1E: ...
  - SLOT_2A: 开关 | SLOT_2B: 完整/精简 | SLOT_3A: 开关
- **特殊注意事项**：（如：是否有 Emeritus 需避开、是否有字数/标题/AI声明要求、是否与 Hirsch/Cappelen/Dever 有关）
- **同步 CV Research Interests**：`...`
```

### 质检清单（生成后逐条自查）
- [ ] **字数控制**：正文总字数在 **450–525 words** 之间（不超 1 页；如学校有更严格字数上限如 500 词，优先精简 `SLOT_2B`）。
- [ ] **事实核查**：点名的每一位教授都通过实时搜索确认**目前仍在该系任教**（未离职、未退休，或若系 Emeritus 未表述为唯一拟跟导师），且研究方向表述准确。
- [ ] **一致性检查**：SoP 第 1 段提到的兴趣与 `SLOT_1E` 点名的教授、`SLOT_3A` 亚里士多德句、以及 `CV_<School>.md` 的 Research Interests 之间没有矛盾或多余项。
- [ ] **去 AI 味检查**：保持申请人原本克制、精准、直接的分析哲学风格。**禁用**空洞套话，如：`delve into`, `tapestry`, `vibrant intellectual community`, `cutting-edge`, `uniquely positioned`, `testament to`, `passionately committed`, `rigorous interdisciplinary environment` 等。
- [ ] **零编造检查**：未编造任何不在第 2 节真实画像内的论文、课程或研究方向。
- [ ] **拼写与标点**：无 `Aristotlian`、`epecially`、`metaonotlogy`、`a Peter Epstein's` 等旧稿笔误；`SLOT_1A` 到 `SLOT_1E` 衔接流畅无语病。
