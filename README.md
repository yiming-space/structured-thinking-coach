# 结构化思维教练

把说不清的问题想清楚，把零散的材料整理成能用的表达。这是一个以中文为主的 Codex Skill。

| 想做什么 | 可以这样说 |
| --- | --- |
| **陪我想** | 「我想培养一个周末爱好，在摄影和徒步之间犹豫。先陪我想想，我希望周末过得怎样。」 |
| **帮我理清** | 「把这些会议记录整理成可发给团队的复盘。标出已确认的事实和待确认的问题。」 |
| **画清逻辑** | 「把这个流程画成一张关系图，标明哪些箭头只是影响假设。」 |

## 它如何工作

- **澄清问题**。区分事实、解释、感受、目标和约束。缺信息时优先问最能改变下一步的 1–2 个问题。
- **检查判断**。按需使用 15 张模型卡，涵盖机会成本、基准率、瓶颈、信息价值和稳健性等方法。保留证据缺口，避免为未知信息编造数字。
- **整理表达**。可用金字塔、MECE、PREP、SCQA 和 5W2H 组织汇报、复盘或行动计划。
- **画清关系**。先确定读者需要看懂的节点和关系，再选图种和布局。表格、文本和可编辑图都可以作为输出。明确提出生成图片时，才调用可用的生图能力。

## 安装到 Codex

在终端执行：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/yiming-space/structured-thinking-coach.git ~/.agents/skills/structured-thinking-coach
```

只给当前项目使用时，把目标目录换成该项目下的 `.agents/skills/structured-thinking-coach`。已有同名技能时，请先检查现有版本。启动新的 Codex 对话后，用 `/skills` 查找技能，或在提示中指定：

> 请用 $structured-thinking-coach 陪我想清楚这个问题。

技能本体是 Markdown 指令和参考材料，使用时无需另装脚本、插件或配置 API 密钥。

## 内容索引

- [SKILL.md](SKILL.md) · 使用入口，包含两种工作方式和共享边界
- [多元模型卡](references/model-cards.md) · 每个模型的适用条件、操作和误用
- [来源登记](references/source-register.md) · 学术出处、历史语境和本项目编写的应用规则
- [图解制作与验证](references/diagram-authoring.md) · 从语义结构到布局、连线及复查
- [黑白视觉规范](references/visual-style.md) · 图解配色、字号、线宽与留白

欢迎通过 [GitHub Issues](https://github.com/yiming-space/structured-thinking-coach/issues) 分享使用案例和改进建议。报告问题时，可用匿名示例代替真实个人资料。

本项目以 [MIT 许可证](LICENSE) 发布。参考资料的出处和引用范围见各文件中的来源说明。
