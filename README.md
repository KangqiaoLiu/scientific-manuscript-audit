# Scientific Manuscript Audit

English | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[![License](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v2.0.0-blue.svg)](CHANGELOG.md)
[![Validation](https://github.com/KangqiaoLiu/scientific-manuscript-audit/actions/workflows/validate.yml/badge.svg)](.github/workflows/validate.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/claim-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/claim-flow-light.svg">
  <img alt="Audit flow: claim, proof needed, evidence, gap, resolution, recommendation." src="docs/claim-flow-light.svg">
</picture>

**Find the manuscript claims that need more evidence before you submit.**

Scientific Manuscript Audit is a source-available skill for Codex and Claude Code. Give it a draft and its supporting material. It checks what the evidence actually establishes, flags the issues that could change a submission decision, and explains what would resolve them.

## A quick example

A paper claims to predict which of two cells fails first. Its analysis ranks their peak temperatures, but the cell that eventually gets hotter need not fail first. The audit would ask the authors to compare the times at which the cells first cross the failure threshold, rather than simply ask for more simulations.

[See the full example](examples/claim-to-endpoint.md) · [Check the scope of a formal proof](examples/formal-verification-scope.md) · [Verify a revision](examples/revision-resolution.md)

## What you get

- **Before submission:** a trace from each central claim to the exact proof, experiment, figure, or primary source that supports it.
- **For formal results:** separate checks of a theorem’s hypotheses, their use in the manuscript, and what was actually machine-verified.
- **After revision:** a check of the new manuscript against the substantive concerns, with remaining blockers separated from minor fixes.

## 📦 Installation

### Codex

Install directly from the repository with Codex's skill installer:

```text
$skill-installer install https://github.com/KangqiaoLiu/scientific-manuscript-audit/tree/main/skills/scientific-manuscript-audit
```

Restart Codex after installation.

A manual project-level installation can use the Agent Skills directory:

```bash
mkdir -p .agents/skills
cp -R skills/scientific-manuscript-audit .agents/skills/
```

### Claude Code CLI

In a Claude Code CLI session, register the repository as a plugin marketplace, install the skill, and reload plugins:

```text
/plugin marketplace add KangqiaoLiu/scientific-manuscript-audit
/plugin install scientific-manuscript-audit@scientific-manuscript-audit
/reload-plugins
```

A manual user-level installation can use:

```bash
mkdir -p ~/.claude/skills
cp -R skills/scientific-manuscript-audit ~/.claude/skills/
```

## Use it

Provide the current draft and any proofs, data, code, figures, or reviewer comments needed for the requested check.

```text
Audit this draft before submission. Start with the strongest result the evidence supports. For each major issue, point to the relevant evidence, explain why it matters, and tell me what would resolve it. Separate checks you ran from checks you could not run.
```

## Scope and limitations

Use only author-owned, public, or explicitly authorized material. The audit is advisory; it does not replace human peer review or editorial judgment. Verify the findings before relying on them, and follow the applicable confidentiality and AI-use policies. See [Responsible Use](RESPONSIBLE_USE.md).

## Evaluation and contribution

The repository includes 60 routing cases and 18 synthetic audit tasks, with a rubric and automated package checks. These are test materials, not evidence that any particular model performs well on real manuscripts.

[Evaluation protocol](docs/EVALUATION.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Citation](CITATION.cff) · [MITNC-1.0 license](LICENSE)

The current distribution is licensed under MITNC-1.0. Rights already granted under Apache 2.0 for earlier distributions remain unaffected. Independent users may continue using the skill with their own chosen tools for their own purposes, subject to the license.
