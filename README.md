# 人文社科论文价值评价系统

一套完整的人文社科学术论文价值评价 pipeline，从论文路由到多 Agent 协同评价，输出结构化的价值判断报告。

## 项目结构

```
├── paper-evaluation-router/       # 论文评价统一入口（路由分发）
│   └── SKILL.md
├── marxist-paper-evaluator/       # 人文社科论文价值评价引擎
│   ├── SKILL.md                   # 主技能定义（v1.3.0）
│   ├── references/                # 评价框架参考文档
│   │   ├── evaluation_framework.md  # 四轴心·十二维度完整定义
│   │   ├── scoring_rubric.md        # 评分量规与等级判定
│   │   └── pdf_handling.md          # PDF 输入处理规范
│   ├── agents/                    # 8 个专业评价 Agent
│   │   ├── field_analyst.md          # 论文类型识别 + 核心主张提取
│   │   ├── reality_reviewer.md       # 轴心 I：现实锚定
│   │   ├── praxis_reviewer.md        # 轴心 II：实践指向
│   │   ├── logic_clarity_reviewer.md # 轴心 III-a：论证严谨性 + 概念清晰度
│   │   ├── innovation_critique_reviewer.md # 轴心 III-b：理论创新 + 批判穿透力
│   │   ├── accountability_reviewer.md # 轴心 IV：公共责任
│   │   ├── quick_evaluator.md        # 快速模式：12 维度一次性评分
│   │   └── synthesizer.md           # 综合评价 + 动态权重 + 诊断报告
│   ├── examples/                  # 使用示例
│   │   └── example_evaluation.md
│   └── templates/                 # 输出模板
│       └── evaluation_report.md
```

## 核心设计

### 路由层（paper-evaluation-router）

根据论文类型和用户意图，自动分发到合适的评价技能：

| 技能 | 论文类型 | 核心追问 |
|------|---------|---------|
| marxist-paper-evaluator | 人文社科论文 | 这篇论文值得写吗？值得公共资金资助吗？ |
| academic-paper-reviewer | 国际期刊投稿论文 | 这篇论文能发表吗？ |
| thesis-reviewer | 学位论文 | 这篇论文能通过答辩吗？ |

### 评价层（marxist-paper-evaluator）

**四大轴心 · 十二维度**：

| 轴心 | 追问 | 维度 |
|------|------|------|
| I 现实锚定 | 说的是真事还是空话？ | 接地性、问题意识、经验基础 |
| II 实践指向 | 有什么用？服务于谁？ | 实践指向性、现实意义、人民立场 |
| III 理论品质 | 论证硬不硬？有没有新东西？ | 论证严谨性、概念清晰度、理论创新性、批判穿透力 |
| IV 公共责任 | 对得起花掉的钱吗？ | 资源使用正当性、可及性与诚实性 |

**8 Agent 协同架构**：Field Analyst（Phase 0）→ 5 Reviewer 并行（Phase 1）→ Synthesizer 收敛（Phase 2）

**v1.3.0 关键特性**：
- 文本类型自适应（论证型 / 阐释型），动态权重矩阵
- PDF 直接输入（自动文本提取）
- 经费免疫规则（无经费研究不扣资源分）
- E 级双路径判定（公式路径 / 强制降级路径）
- 跨轴心收敛检查

## 使用方式

这些是 Claude Code 技能文件。安装方式：

```bash
# 复制到项目的 .claude/skills/ 目录
cp -r paper-evaluation-router ~/your-project/.claude/skills/
cp -r marxist-paper-evaluator ~/your-project/.claude/skills/
```

在 Claude Code 中触发：
```
评价这篇论文：/path/to/论文.pdf
快速评价这篇论文：[粘贴文本]
从接地性和现实意义角度分析：[内容]
```

## 版本

当前版本：v1.3.0（2026-06-23）

## 许可证

MIT License

## 设计方法论来源

本系统的评价框架从多个思想来源汲取养分，包括但不限于：马克思主义哲学对"理论脱离现实"的警惕、分析哲学对论证清晰度的要求、公共政策评估中的投入产出分析，以及开源社区中多个论文评价工具的方法论。
