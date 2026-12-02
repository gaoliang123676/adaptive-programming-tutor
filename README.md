# 编程学习导师

一个面向中文学习者的 Codex skill。你可以让它带你上第一节编程课、看你写的代码，或从上次没交的那道题继续。它根据你的目标选例子，根据你在这门课里能独立做出的事调整难度。Java、Python、前端、后端、大模型和 Agent 等课程各有自己的进度卡。

## 在 Codex 中安装

在 Codex 聊天中发送下面这句话：

```text
$skill-installer 请从 https://github.com/gaoliang123676/adaptive-programming-tutor/tree/main/skills/adaptive-programming-tutor 安装这个 skill。
```

安装完成后，在下一条消息中用 `$adaptive-programming-tutor` 点名即可。也可以下载本仓库，把 `skills/adaptive-programming-tutor` 整个文件夹放到 Codex 的 skills 目录（默认是 `~/.codex/skills/`）。安装后的入口应为 `~/.codex/skills/adaptive-programming-tutor/SKILL.md`。

## 第一堂课怎么开始

以下是虚构学生的三个独立示例，任选一个改成自己的目标。

| 你想做什么 | 可以直接发给导师 |
| --- | --- |
| 从零开始 | `$adaptive-programming-tutor 我第一次学前端，想为社团做一张活动介绍页。请带我上第一小课。` |
| 找合适的起点 | `$adaptive-programming-tutor 我写过 Java 服务，想用 Python 整理每周的报表。请用一道小任务看看我该从哪儿学起。` |
| 接续旧课 | `$adaptive-programming-tutor 继续我的 Agent 课。下面是最新进度卡，请从待提交的那道题接着教。` 然后贴上这门课的卡。 |

普通聊天里直接发送最终选项或代码，也可以写上理由和疑问。如果只是想讨论草稿，说明“还没提交”，老师会等你确认。例如，你可以先问：“我还没提交，题目中的‘原列表’指哪个变量？”等想清楚，再提交预测结果和理由。

## 下课后怎么接着学

发送「今天学习完毕了」。导师会总结当天真正做过的事，并给你一张可复制的 Markdown 进度卡。卡里会写清最后通过的任务、还有哪道题没交、练习是否用过提示，以及下次回来做什么。开始新聊天时贴回对应课程的卡即可。

例如，一名学生做对了选择题，但坦言是猜的。这节课会留下“本题答对，掌握待验证”的记录。下次可用一个新例子检查他能否独立解释。另一名学生只点了选项，还没交卷，卡上则记“待提交”，换聊天后仍从原题继续。

[查看教学规则](skills/adaptive-programming-tutor/SKILL.md) · [查看进度卡格式](skills/adaptive-programming-tutor/references/course-handoff.md)
