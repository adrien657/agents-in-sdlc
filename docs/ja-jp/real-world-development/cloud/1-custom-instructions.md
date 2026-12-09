---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を扱うとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知っておくべき背景情報がある場合は、そのコンテキストを利用できるようにします。[指示ファイル][instruction-files]を使うと、何をしてほしいかだけでなく、どのように実行してほしいかを伝えられます。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパス固有の指示ファイルを使い、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える方法を確認する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では指示を更新する前と後で同じプロンプトを実行しません。Copilot cloud agent は GitHub Issue に対して非同期で動作するため、リアルタイムで並べて効果を示すのは困難です。後の演習で cloud agent が作成した pull request をレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。内容は次のとおりです。

- データレイヤーには必ず単体テストを用意する。
- UI はダークモードにし、現代的な見た目にする。
- TSDoc のドキュメントコメントをコードに追加する。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加する。

指示ファイルを使い、これらのプラクティスに沿って作業するための情報を Copilot に提供します。

### カスタム指示

カスタム指示を使うと、Copilot にコンテキストと設定を提供でき、コーディングスタイルや要件を理解させられます。希望するコーディング規約、ライブラリ、コードに含めるコメントの種類を指定できます。リポジトリ全体に適用する指示や、特定のファイル種類やタスクに適用する指示を作成できます。

指示ファイルには2つの種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。多くのリクエストで役立つ、技術スタック、開発中のもの、ベストプラクティスなど、プロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種類に対するガイドラインを提供します。TypeScript や Astro などの言語、UI コンポーネントの作成、新しい単体テスト一式などが対象になります。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` フロントマターを持つ `*.instructions.md` ファイルをコード生成時に使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準に基づく指示ファイルも[サポートしています][custom-instructions-support]。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成について詳しく扱うのはこのワークショップの範囲外ですが、サンプルプロジェクトの例は一般的な方法を示しています。

- `copilot-instructions.md` には、構築中のもの、プロジェクト構成、全体に適用するコーディング標準など、プロジェクトレベルの指示を記載します。
- `*.instructions.md` ファイルには、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種類やタスクに固有の指示を記載します。
- 自然な言葉で、明確なガイダンスと例を使って記述します。

指示ファイルを作成する方法も、AI を使う方法も1つではありません。試しながら、プロジェクトに合った方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した指示ファイルを用意すると役立ちます。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの指示があります。
>
> Copilot に指示ファイルの作成を支援させることもできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、各環境で方法は異なります。該当するレッスンで手順を説明します。
>
> テンプレートや出発点を探すには、指示ファイル、カスタムエージェントなどのリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる、中心的な `copilot-instructions.md` と各タスク向けの `*.instructions.md` ファイルを読みます。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内には **GitHub Actions Workflows** の指示もあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これはリポジトリのルートからの相対 glob で、指示が適用されるファイルを決めます。ここでは、`**/*.test.ts` に一致する TypeScript のテストファイルなどが対象です。
5. このプロジェクトで単体テストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで移動し、`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内の既存ファイルへのリンクを確認します。大きな指示セットを小さく再利用可能なファイルに分け、コード生成の例を Copilot に示せます。ここに記載されたパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc とファイルヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

この演習で編集するのは、コード内の TSDoc とファイルレベルのコメントヘッダーを必須にするプロジェクト共通ルールです。後の演習で Issue を割り当てると、cloud agent はこの指示に従います。

編集の前に、作業用ブランチを作成します。cloud agent は Issue の対象ブランチから指示を読み込みますが、変更をコミットする際もブランチを使います。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は、Copilot にプロジェクトレベルの情報を提供するファイルです。コーディング標準を記載して提案の質を高めます。

1. `.github/copilot-instructions.md` を開きます。
2. 27行目付近にある **Code formatting requirements** セクションを見つけます。既存の標準を確認します。コード内ドキュメントのルールはまだないため、生成されたヘルパーにドキュメントコメントがありません。
3. 既存の標準の直後に、ファイルヘッダーと TSDoc を追加する次の Markdown 行を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリレベルの `.github/copilot-instructions.md` は全体に適用するガイダンスに、`*.instructions.md` は言語、ファイル種類、タスクに固有の指示に適しています。今回追加したドキュメントコメントのルールはプロジェクト全体の標準なので、リポジトリレベルのファイルが適切です。

## 指示の変更をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチから指示を読み込みます。次の演習で Copilot に Issue を割り当てると、Copilot は `main` からブランチを作成するため、指示を利用できるようにするには `main` にマージする必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けた pull request を開き、マージします。次の演習で cloud agent が Issue に取り組むとき、これらの指示を読み込みます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチを作成せず、`main` に直接コミットできます。ここでは実際のプロジェクトに近い手順を練習するためにブランチを使っています。

## まとめと次のステップ

Copilot がこのプロジェクトの指示ファイルからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。残りのハーネスで cloud agent が作成する PR をレビューするときに、その標準が使われていることを確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム指示を書く5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
