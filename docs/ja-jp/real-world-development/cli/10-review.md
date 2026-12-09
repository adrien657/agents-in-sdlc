---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2つの pull request、再利用できるカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローを進めました。具体的には、次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、用意されているフィルター機能の Issue を見つけた。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初の pull request (PR) を手動でマージした。
- フィルター機能の Issue から開始し、Plan モードで方針を定め、Autopilot モードで構築して、Interactive モードでレビューした。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認した。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの検証情報を確認した。
- フィルター機能全体をレビューし、フィルター機能の PR に Agent Merge を許可した。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使えるスラッシュコマンドを確認した。

## 作成したもの

このワークショップでは、更新済みの `main` からそれぞれ別のブランチを作成し、2つの PR を作成します。

1. **星評価:** 既存の `starRating` と未評価の場合の表示をゲームカードに追加する。
2. **フィルター機能と品質ワークフロー:** フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを含める。

フィルター機能の計画から PR の作成までは、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、作業を1つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー確認など、複数の方法でコードを検証しました。`quality-checks` スキルは、単体テスト、lint、型チェックを新しいレポート形式で実行しました。QA はこれらの結果に要件とテストカバレッジのレビューを加え、PR 前の確認をまとめました。

テストは実際の不足を埋めるために追加します。新しいテストが不要と判断される QA の実行もあります。マージを許可する前に、コードと根拠を確認し、変更後は影響を受ける検証を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業の結果に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整できます。指示は標準を定め、スキルは繰り返し実行するタスクをまとめ、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選択します。**Plan** は実装前に方針を検討するとき、**Interactive** は範囲を絞った変更を進めながら状況を確認するとき、**Autopilot** は範囲が明確なタスクを任せるときに利用できます。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

ツールやインフラと同じように、コンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えると、結果が大きく変わります。

## さらに試す

主要なワークフローを学びました。Copilot CLI には、ほかにも次の機能があります。

- `/review` でコードレビューエージェントに変更を分析させる。
- `/rubber-duck` で問題を相談し、別の視点を得る。
- `/fleet` で独立したサブタスクを並列に進める。
- `/worktree` で別のタスクを分離する。
- `/delegate` でタスクを Copilot cloud agent に送る。

## 次のステップ

ツールの使い方を上達させるには、使い続けるのが一番です。本番コード、趣味のコード、いつか作ろうと思っていた小さなアプリなどで活用してください。チームと学びを共有し、お互いの経験から学びましょう。いつものように、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張したい場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境も確認するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
