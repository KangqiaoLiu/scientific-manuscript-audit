# Scientific Manuscript Audit


[English](README.md) | [简体中文](README.zh-CN.md) | 日本語

[![License](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v2.0.0-blue.svg)](CHANGELOG.md)
[![Validation](https://github.com/KangqiaoLiu/scientific-manuscript-audit/actions/workflows/validate.yml/badge.svg)](.github/workflows/validate.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/claim-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/claim-flow-light.svg">
  <img alt="点検の流れ：主張、必要な立証、証拠、残る問題、解決策、推奨結論。" src="docs/claim-flow-light.svg">
</picture>

**投稿前に、どの主張に追加の根拠が必要かを確認する。**

Scientific Manuscript Audit は、Codex と Claude Code 向けのソース公開型スキルです。原稿と関連資料をもとに、根拠がどこまで結論を支えるかを確認し、投稿判断に影響する問題とその解決方法を示します。

## 簡単な例

二つの電池セルのどちらが先に故障するかを予測する論文が、各セルの最高温度だけを比較しているとします。最終的に温度が高くなるセルが先に故障するとは限りません。この場合は、単にシミュレーションを増やすのではなく、各セルが故障の閾値に初めて達する時刻を比較するよう求めます。

[例の全文](examples/claim-to-endpoint.md) · [形式証明の範囲](examples/formal-verification-scope.md) · [改訂の確認](examples/revision-resolution.md)

## 確認できること

- **投稿前：** 中心的な主張を、それを支える証明、実験、図表、一次文献に対応づけます。
- **形式証明がある場合：** 定理の仮定、原稿での適用、機械検証された命題の範囲を分けて確認します。
- **改訂後：** 改訂稿を主要な指摘に照らして確認し、投稿判断に影響する問題と軽微な修正を区別します。

## 📦 インストール

### Codex

Codex の skill installer から直接インストールできます。

```text
$skill-installer install https://github.com/KangqiaoLiu/scientific-manuscript-audit/tree/main/skills/scientific-manuscript-audit
```

インストール後に Codex を再起動してください。

プロジェクト単位で手動インストールする場合：

```bash
mkdir -p .agents/skills
cp -R skills/scientific-manuscript-audit .agents/skills/
```

### Claude Code CLI

Claude Code CLI セッション内で、このリポジトリをプラグイン・マーケットプレイスとして登録し、スキルをインストールしてからプラグインを再読み込みします。

```text
/plugin marketplace add KangqiaoLiu/scientific-manuscript-audit
/plugin install scientific-manuscript-audit@scientific-manuscript-audit
/reload-plugins
```

ユーザー単位で手動インストールする場合：

```bash
mkdir -p ~/.claude/skills
cp -R skills/scientific-manuscript-audit ~/.claude/skills/
```

## 使用例

最新版の原稿と、確認に必要な証明、データ、コード、図表、査読コメントを渡してください。

```text
この原稿を投稿前に点検してください。まず根拠が支える最も重要な結果を示してください。主要な問題ごとに、該当する根拠、問題の重要性、解決方法を説明し、実施できた確認とできなかった確認を区別してください。
```

## 対象範囲と限界

著者自身が所有する資料、公開資料、または明示的な許可を得た資料のみを使用してください。結果は参考情報であり、人間による査読や編集判断の代わりではありません。結果を検証し、機密保持と AI 利用に関する規則に従ってください。[責任ある利用](RESPONSIBLE_USE.md)を参照してください。

## 評価と貢献

リポジトリには、スキル選択の確認用ケース 60 件と合成監査課題 18 件、評価基準、自動パッケージ検証が含まれます。これらは評価用の資料であり、特定のモデルが実際の原稿で高い性能を示すことを保証するものではありません。

[評価手順](docs/EVALUATION.md) · [貢献ガイド](CONTRIBUTING.md) · [変更履歴](CHANGELOG.md) · [引用情報](CITATION.cff) · [MITNC-1.0 ライセンス](LICENSE)

現在の配布物には MITNC-1.0 が適用されます。以前の配布物に Apache 2.0 で付与された権利は影響を受けません。独立した利用者はライセンスの条件に従い、自ら選んだツールを引き続き使用できます。
