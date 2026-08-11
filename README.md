# 捷克语本地化评测集

**Czech Localization Evaluation Set for LLM-Generated Marketing Copy**

一个面向「中国品牌出海捷克市场」场景的 LLM 本地化质量评测集：30 条定向构造的中文营销文案 × 2 个模型 = 60 条输出，由捷克语 C1 母语水平标注者逐条分类标注。

**Youran Shao** · 2026 年 8 月 · 独立设计、执行与标注

---

## 核心发现

**1. 两个模型的语体默认值系统性相反（7/7）**
7 条含第二人称的文案中，模型 A 全部默认非正式的 ty，模型 B 全部默认正式的 vy，无一例外。同一批素材换个模型，品牌人设就从"朋友"整体漂移到"柜台"。

> **一处说明**：7 条中有 1 条（A3），模型 A 主动给出了 ty 与 vy 两个版本并列，评测取其首位输出（ty）。这一例并不削弱结论——它说明该模型的 ty 默认不是无意识的：它识别出了语体歧义，但排序时仍把 ty 放在第一位。


**2. 失败集中在语用层而非语法层（61% vs 16%）**
56 个错误标记中，词汇生硬、文化适配失败、漏译加戏合计 61%；纯形态学错误（格变、性数一致）仅 16%。这类错误自动指标查不出来，只能由母语者判断。

**3. 平台与营销生态术语是最贵的坑，且两个模型同时失效**
11 条判定为不可用（严重度 3）的输出中，6 条来自中国平台名、中国购物节、社媒功能本地叫法这三个测试点——两个模型全部翻车，且失败方式一致。

按测试组排序，错误率最高的是网络梗（90%，平均严重度 2.11）与性数一致（87.5%），最低的是数字促销（50%，1.33）。**越接近纯信息传递越安全，越承载品牌语气越危险。**

---

## 目录结构

```
czech-localization-eval/
├── README.md                        本文件
├── index.html                       展示页（双语可切换，单文件无依赖）
├── docs/
│   ├── 结论一页纸_中英.md            完整结论与投放建议
│   └── 错误分类与严重度标准.md        标注规范
└── data/
    ├── 捷克语本地化评测集_标注表.xlsx  完整标注表（4 个工作表）
    ├── annotations.csv               60 条标注，机器可读
    └── prompts.csv                   30 条中文原文与测试点
```

**标注表包含四个工作表**：方法与测试条件 · 标注表（60 行完整数据）· 错误代码 · 结果汇总（公式自动计算）

---

## 方法概要

| 项目 | 内容 |
|---|---|
| 样本 | 30 条中文营销文案，覆盖社媒口播、电商客服、促销、平台功能说明 |
| 设计 | 非随机抽样，按捷克语 7 个已知失效点定向构造（语体、性数、外来词格变、文化梗、数词支配、平台术语、长句语序）|
| 执行 | 每条用同一段 prompt 分别测试 2 个模型，共 60 条输出 |
| 标注 | 7 类错误代码 + 3 级严重度，每条错误附母语修改版本 |
| 标注者 | 1 人，捷克语 C1 |

---

## 对投放的意义

1. **模型选型要看默认语体，不只看质量分。** 面向 18–35 岁社媒受众的账号应优先选择默认 ty 的模型，或在 prompt 中强制指定语体。
2. **建立术语表比换模型更有效。** 平台名、购物节、功能术语固化为对照表前置注入即可解决，这一类占了严重错误的一半以上。
3. **母语抽检不可省略，但可以定向。** 数字促销类风险低可放宽比例；网络梗与情绪表达类应 100% 人工过审。

---

## 方法局限

样本量 30 条、单次采样、单标注者，无重复测试与标注者间一致性检验；模型经网页端访问而非 API，版本与温度不可控。结论适用于方向判断，不足以作为模型选型的唯一依据。ty/vy 一项因规律完全一致且可解释，稳健性相对较高。

后续扩充的优先级是**盲测与第二标注者**，而非单纯增加样本量。

---

## English Summary

A hypothesis-driven evaluation set for LLM localization quality, built around one concrete scenario: Chinese brands entering the Czech market. 30 Chinese marketing items were constructed to target seven known Czech failure points, run against two models under an identical prompt, and annotated by a Czech C1 speaker using a 7-code error taxonomy and a 3-level severity scale.

**Key findings.** The two models default to opposite formality registers in all seven second-person items. Pragmatic failures — unnatural lexis, cultural adaptation, fidelity — account for 61% of error tags, against 16% for purely morphological errors. Six of eleven unusable outputs stem from a single class: Chinese platform names, shopping festivals, and the local naming of social media features, where both models failed identically.

Full findings in `docs/结论一页纸_中英.md`. Open `index.html` and switch to EN for the visual report.
