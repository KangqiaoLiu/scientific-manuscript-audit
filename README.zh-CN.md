# Scientific Manuscript Audit


[English](README.md) | 简体中文 | [日本語](README.ja.md)

[![License](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v2.0.0-blue.svg)](CHANGELOG.md)
[![Validation](https://github.com/KangqiaoLiu/scientific-manuscript-audit/actions/workflows/validate.yml/badge.svg)](.github/workflows/validate.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/claim-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/claim-flow-light.svg">
  <img alt="审查流程：论文主张、所需证明、实际证据、证据缺口、解决办法、审查建议。" src="docs/claim-flow-light.svg">
</picture>

**投稿前，找出论文里哪些主张还缺证据。**

Scientific Manuscript Audit 是面向 Codex 和 Claude Code 的源码公开技能。给它当前稿件和支撑材料，它会检查证据究竟支持哪些结论，指出可能影响投稿判断的问题，并说明怎么解决。

## 一个例子

一篇论文声称可以预测两个电芯中哪个会先失效，但分析只比较了各自的最高温度。最终温度更高的电芯未必先失效。审查应要求作者比较两个电芯首次达到失效阈值的时间，而不是笼统地要求多跑几组模拟。

[完整示例](examples/claim-to-endpoint.md) · [形式化证明的范围](examples/formal-verification-scope.md) · [修订核查](examples/revision-resolution.md)

## 你会得到什么

- **投稿前：** 把每条核心主张对应到支撑它的具体证明、实验、图表或原始文献。
- **涉及形式化证明时：** 分别核查定理假设、稿件里的具体应用，以及机器实际验证了什么。
- **修订后：** 对照实质性审稿意见检查新稿，区分仍影响投稿判断的问题和小修。

## 📦 安装

### Codex

使用 Codex 的 skill installer 直接从仓库安装：

```text
$skill-installer install https://github.com/KangqiaoLiu/scientific-manuscript-audit/tree/main/skills/scientific-manuscript-audit
```

安装后重启 Codex。

也可以在项目级 Agent Skills 目录中手动安装：

```bash
mkdir -p .agents/skills
cp -R skills/scientific-manuscript-audit .agents/skills/
```

### Claude Code CLI

在 Claude Code CLI 会话中，将该仓库注册为插件市场、安装技能并重新加载插件：

```text
/plugin marketplace add KangqiaoLiu/scientific-manuscript-audit
/plugin install scientific-manuscript-audit@scientific-manuscript-audit
/reload-plugins
```

也可以在用户级目录中手动安装：

```bash
mkdir -p ~/.claude/skills
cp -R skills/scientific-manuscript-audit ~/.claude/skills/
```

## 使用示例

提供当前稿件及审查所需的证明、数据、代码、图表或审稿意见。

```text
请在投稿前审查这份稿件。先说明证据支持的最强结论。对每项重要问题，指出相关证据、解释为什么重要，以及如何解决。区分已完成的核查与未能完成的核查。
```

## 适用范围与局限

仅用于作者自有、已公开或获明确授权的材料。审查结果仅供参考，不替代人工同行评审或编辑判断。使用前请核实结论，并遵守适用的保密和 AI 使用规则。见[负责任使用说明](RESPONSIBLE_USE.md)。

## 评测与贡献

仓库包含 60 个技能触发案例和 18 个合成审查任务，以及评分规则和自动打包检查。这些是评测材料，不代表任何特定模型在真实稿件上的表现。

[评测流程](docs/EVALUATION.md) · [参与贡献](CONTRIBUTING.md) · [更新记录](CHANGELOG.md) · [引用信息](CITATION.cff) · [MITNC-1.0 许可](LICENSE)

当前版本采用 MITNC-1.0。此前版本已按 Apache 2.0 授予的权利不受影响。独立用户仍可依照许可条款使用自己选择的工具。
