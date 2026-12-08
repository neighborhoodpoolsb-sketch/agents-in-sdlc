---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなど、さまざまな問題があります。GitHub Copilot のクラウドエージェントは、コードの更新や機能追加などのタスクを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、手間のかかるタスクを任せて開発プロセスを加速し、開発者はより大きな課題に集中できます。

Copilot クラウドエージェントを使って、次の操作を行います。

- コード生成環境をカスタマイズする。
- 操作を安全に実行できるようにする。
- 範囲を明確に定めた Issue の重要性を確認する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対応したい技術的負債があります。初期バージョンのサイトを開発した契約業者は、ドキュメントを適切な状態で残していませんでした。実際、ドキュメントがまったくありません。最初の作業として、アプリケーションのエクスポートされたすべての関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のタイトル（関連ゲーム）を表示します。まだ仕上げる必要はありませんが、UX の受け入れテストに使える状態にしたいとのことです。この作業は現在ブロッカーですが、優先度の高い別の Issue があります。

どちらも、優先順位を下げられやすいタスクです。Copilot クラウドエージェントに割り当てると、開発者が別の作業に取り組んでいる間に非同期で処理できます。後から作業をレビューして、期待どおりの結果かどうか確認できます。

## GitHub Copilot クラウドエージェントの概要

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同様に、バックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、いくつかの方法で作業を依頼できます。割り当てると、Copilot は進捗を追跡するドラフトのプルリクエストを作成し、環境をセットアップしてタスクに取り組みます。作業中も完了後も、Copilot のセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はありません。考える手間を省けるわけではありません。一見簡単な操作でも、詳しく調べると複雑なことがあります。[Copilot クラウドエージェントに依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階を踏んで学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と、それが Copilot をどう導くかを確認しました。カスタム指示を使う演習をすでに完了していれば、`.github/copilot-instructions.md` が機能することを確認しています。まだであれば、ここで簡単に確認しましょう。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認して、後でその影響を確認できるようにします。

リポジトリの GitHub Web UI で次のファイルを開きます。Codespace を起動済みの場合は、そちらで開いてもかまいません。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターを確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで **Code lacks documentation** Issue をクラウドエージェントに割り当てると、プルリクエストに TSDoc のドキュメントコメント、TypeScript の規約、コメントヘッダーが反映されます。後の演習で PR をレビューするときに、改めて確認します。

## Copilot クラウドエージェントの開発環境をセットアップする

コードの作成では、誰が作業する場合でも、必要な開発ツールや依存関係をインストールするための環境設定が必要になることがあります。Copilot にタスクを割り当てる場合も同様で、Copilot はソフトウェアエンジニアのように作業します。

クラウドエージェントは、作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` ファイルで設定する[専用のセットアップワークフロー][setup-workflow]を作成すると、作業開始前に環境をカスタマイズし、必要な開発ツールや依存関係を用意できます。このラボの進行を簡単にするため、あらかじめ設定されています。単一の Astro アプリ用に、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションとシードを適用した SQLite データベースを Copilot が利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に対して最低限の権限を設定します。Copilot は自分の操作に使うトークンを別に受け取ります。
    permissions:
      # セットアップ手順でリポジトリをクローンする場合（依存関係のインストールなど）は、`contents: read` 権限が必要です。クローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js（アプリ全体は Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ローカルの SQLite データベースをマイグレーションしてシードし、ビルドとテスト用のデータを用意します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローファイルとよく似ていますが、いくつか重要な点があります。

- `copilot-setup-steps` という単一のジョブがあります。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあるため、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずに、正常に動くかテストするのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり、まったく記載されていなかったりするプロジェクトは少なくありません。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成が得意なため、クラウドエージェントに割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを作成し、後の演習で作業をレビューします。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して、新しい Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    私たちの組織では、役立つ場合に関数やメソッドに TSDoc のドキュメントコメントを付けることを求めています。しかし、最近の更新ではこの標準に従っていません。動作を明確にするために有用なドキュメントコメントを追加し、既存のコードを更新する必要があります。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が ToDo リストを作成したことを確認できます。

> [!NOTE]
> Copilot の ToDo リストが PR に表示されるまで数分かかることがあります。Copilot は環境（前に説明したワークフロー）を作成し、プロジェクトを分析して、問題に取り組む方法を判断しています。

13. リストと、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するため、ウィンドウの再読み込みが必要な場合があります。

16. ライブセッションをスクロールして、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を考えて、コードを作成するまでの流れを確認できます。

完了まで数分かかる場合があります。Copilot クラウドエージェントの主な利点は、タスクを非同期で実行し、開発者が別の作業に集中できることです。別のタスクもクラウドエージェントに割り当ててから、アプリケーションへの機能追加に取り組みましょう。

## ゲーム詳細ページに関連ゲームのセクションを追加する

前に説明したように、GitHub Copilot クラウドエージェントの大きな利点の 1 つは、作業を分担できることです。デザインチーム向けに関連ゲームのセクションを追加する作業自体は長くかからないかもしれませんが、その間に別の作業も進められます。クラウドエージェントに依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    ゲーム詳細ページに関連ゲームを表示して、もっと多くのゲームを見つけられるようにしたいと考えています。デザインチームは UX を試し、受け入れテストを行いたいと考えています。要件は次のとおりです。

   - `src/lib/` に、指定したゲームを除き、同じカテゴリに属するほかのゲームを返すデータアクセスヘルパーを追加する
   - ヘルパーを使って、ゲーム詳細ページに「関連ゲーム」セクションを表示する
   - 関連ゲームがない場合に対応する
   - 新しいヘルパーのユニットテストを作成する
   - PR を作成する前に、すべてのテストが成功することを確認する
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を開始したことを示す 👀 が Issue の最初のコメントに表示されます。

![Copilot が Issue に取り組んでいることを目の絵文字で示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組み始めました。Copilot クラウドエージェントはソフトウェアエンジニアと同じように動作します。作業を常に監視する必要はなく、完了後にレビューできます。次はカスタムエージェントの作成と使用を確認しましょう。

## まとめと次のステップ

[GitHub Copilot クラウドエージェント][copilot-agents]について学びました。クラウドエージェントに Issue を割り当てると、非同期に作業を実行できます。技術的負債への対応、新機能の作成、コードの別フレームワークへの移行などを依頼できます。

この演習では、次の内容を確認しました。

- コード生成環境をカスタマイズする。
- 操作を安全に実行できるようにする。
- 範囲を明確に定めた Issue の重要性を確認する。
- Issue を Copilot に割り当てる。

クラウドエージェントがバックグラウンドで作業している間に、カスタムエージェントの作成と利用に取り組みましょう。[クラウドエージェントは MCP サーバー][cloud-agent-mcp]も使用できます。また、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
