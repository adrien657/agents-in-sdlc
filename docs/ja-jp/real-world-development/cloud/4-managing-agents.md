---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習で、ユーザー体験の向上と機能追加を目的とする3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。たとえば、GitHub.com の[エージェントページ][agents-page]を使うと、オープンな pull request (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べ、進行中のセッションに追加の指示を出すこともできます。

このレッスンでは、次の内容を学びます。

- エージェントページで cloud agent のタスクを監視する。
- 進行中のセッションに指示して、機能を追加する。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加するとよいと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業をすでに進めているため、同じ機能に含めるのが合理的です。エージェントに追加の指示を出し、ハイコントラストだけでなくライトモードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードベースのドキュメント更新。
   - ゲームを変更する API の生成。
   - Web サイトへのハイコントラストモードの追加。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。たとえば、次のような作業があります。
   - リポジトリのコードをチェックアウトする。
   - Copilot が使う環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するための操作を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示される PR ペインも確認します。PR と変更されたファイルを確認して、作業を監視できます。

## cloud agent に追加の指示を出す

実行中のタスクを確認したので、ハイコントラストモードに取り組んでいる Copilot にライトモードの切り替えも追加するよう依頼します。

1. ハイコントラストモードを追加するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

   ![ミッションコントロールのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セッションを数分間確認し、セットアップが完了して作業が始まったことを示すメッセージが表示されるまで待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![クラウドエージェントのタスク画面で、作業中のセッションに指示を出すダイアログを示したスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が依頼を認識し、作業の計画に含めたことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取りかかります。メッセージを送信した時点で進行中の手順を終えると、新しい依頼を作業の流れに取り込みます。

この処理にも数分かかるため、これまでに学んだ内容を振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視してガイドする中心的な場所である Copilot エージェントページを確認しました。ミッションコントロールから、進行中および完了したタスクの追跡、実行内容のレビュー、進行中の作業への指示を行えます。

このレッスンでは、次の内容を学びました。

- ミッションコントロールとエージェントページで cloud agent のタスクを監視した。
- 進行中のセッションに機能追加を依頼した。

Copilot がアクセシビリティ機能を完成させている間に、次は[Copilot が作成した pull request を改善します][next-lesson]。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
