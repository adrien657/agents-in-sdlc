---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルター機能、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルター機能の実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストはすべて1つのブランチに保存されています。まとめてレビューし、pull request を開きましょう。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡潔にするため、フィルター機能と品質改善の作業を同じセッションとブランチで進め、1つの PR にまとめました。

このレッスンでは、次の内容を学びます。

- Agent Merge と、マージまでのライフサイクルを自動化する仕組みを確認する。
- 機能の PR 全体と検証の根拠を確認する。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認する。

## シナリオ

フィルター機能のワークフローでは、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys では、マージの許可は開発者が管理しながら、PR の残りの作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app で pull request をマージするまでに必要な残りの作業を自動化します。有効にすると、アプリのセッションが PR を読み取り、失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要に応じたリベースなど、マージを妨げる問題に対処します。GitHub が許可すると、PR をマージします。Agent Merge はバックグラウンドで実行され、アプリの再起動後も継続し、PR がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその作業を任せられますが、コードの編集やマージには引き続き明示的な許可が必要です。マージ権限を与える前に、許可される操作と作業内容をレビューしてください。

## Agent Merge で PR を管理する

コードの作成とレビューが終わったら、Agent Merge に PR プロセスを管理させます。

1. エージェントピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。ドロップダウンの項目を選んだだけでは開始されません。

Agent Merge のプロセスが始まり、次の処理を行います。

- タイトルと説明を含む pull request を作成します。
- Issue からセッションを開始した場合は、説明本文で関連する Issue を参照します。
- リベースを行うか、ターゲットブランチとのマージ競合に対処します。
- CI を監視し、すべてのチェックが成功することを確認します。
- ほかの開発者や Copilot code review からのフィードバックを確認し、コメントを解決するよう更新します。
- すべてが成功すると、PR を自動的にマージするよう設定できます。

すべてのチェックが成功したら、Agent Merge に PR もマージさせます。

5. マージを許可する前に、PR の差分と検証の根拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. 次のようにエージェントへ明示的に指示して、マージを依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. 進捗を確認し、報告された問題を解決します。続行前に PR の状態が **Merged** になったことを確認してください。マージの許可が有効になっていることや、エージェントが実行中であることは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限不足を回避しません。続行する前に、そのような問題を解決してください。

## まとめと次のステップ

コード生成、テストと検証、pull request のプロセスなど、開発プロセスの複数の部分を自動化しました。このレッスンでは、次の作業を行いました。

- Agent Merge と、マージまでのライフサイクルを自動化する仕組みを学んだ。
- 機能の PR 全体と検証の根拠を確認した。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認した。

次は、[既存のキャンバスを使い、トリアージキャンバスを作成します][next-lesson]。エージェントと一緒に作業を確認、計画、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で Issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
