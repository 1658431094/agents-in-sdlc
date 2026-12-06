---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織は、未解決のセキュリティ問題、更新が必要なレガシーコード、バックログに残った機能要望など、技術的負債に直面しています。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフトのプルリクエスト (PR) を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

この演習では、コード生成環境のカスタマイズ、安全な操作、範囲の明確な issue の重要性、Copilot への issue の割り当てを学びます。

具体的には、次の内容を扱います。

- コード生成環境をカスタマイズする。
- 操作を安全に行う方法を確認する。
- issue の範囲を明確に定義する重要性を学ぶ。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には技術的負債があります。最初のサイトを作成した委託先がドキュメントを十分に作成しなかったため、まずアプリケーションのエクスポート関数すべてに TSDoc コメントを追加したいと考えています。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに同じカテゴリの別タイトルを表示して、利用者がほかのゲームも探せるようにします。まずは UX の受け入れテストに使える簡単な実装が必要です。現在はブロッカーですが、優先度の高い issue がほかにあります。

このように後回しになりやすい作業は、Copilot cloud agent に割り当てるのに適しています。非同期で処理している間にほかの作業を続け、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば [GitHub issue を Copilot に割り当て][assign-issue]ます。割り当て後、Copilot は進捗を追跡するドラフト PR を作成し、環境を準備して作業を始めます。処理中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

### 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。作業の検討を省略できるわけではなく、一見簡単な操作にも複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階的に進めながら学び、試し、調整します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

### このリポジトリのカスタム指示

前の演習では、カスタム指示が Copilot を導く仕組みを確認しました。cloud agent に作業を割り当てる前に、リポジトリに含まれる次の指示ファイルを読み取り専用で確認してください。

- `.github/copilot-instructions.md`: **Code standards** の TypeScript 規約と TSDoc コメントの指針を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が `**/*.test.ts` に指示を適用することを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てます。生成された PR で、これらの指示による TSDoc コメント、TypeScript 規約、ファイルヘッダーを確認してください。

## Copilot cloud agent の開発環境を設定する

コードの作成には、通常、適切な環境と初期化スクリプトが必要です。Copilot にタスクを割り当てる場合も同様です。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` に設定する[セットアップワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールや依存関係をインストールできます。このラボには、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用ブラウザー、単一 Astro アプリ用にマイグレーションとシードを済ませた SQLite データベースを利用できるよう、次のワークフローが事前に用意されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順に必要な最小限の権限* を設定します。Copilot の操作には専用のトークンが付与されます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。クローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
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

このファイルには、Copilot が PR の作業を始める前に GitHub Actions で実行する `copilot-setup-steps` ジョブが 1 つあります。`workflow_dispatch` トリガーを使うと、Copilot による実行を待たずにリポジトリの **Actions** タブからワークフローを手動実行し、正常に動くかテストできます。

## ドキュメントを追加する issue を作成して割り当てる

ドキュメントの不足は、生産性を低下させ、コードベースの保守や新しいメンバーの受け入れを難しくします。Copilot はドキュメント作成を支援できるため、cloud agent に割り当てます。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の文を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。

   ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成された PR を開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。PR が一覧に表示されない場合は、少し待ってブラウザーを更新します。
12. 数分後、Copilot が作成した todo リストが表示されます。

> [!NOTE]
> Copilot が環境を作成し (前述のワークフローを実行し)、プロジェクトを分析して、問題に取り組む方針を決めるため、todo リストの表示には数分かかる場合があります。

13. todo リストと実行予定のタスクを確認します。
14. PR のタイムラインを下にスクロールし、Copilot が issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを見るために、ブラウザーを更新する必要がある場合があります。

16. ライブセッションをスクロールし、Copilot がコードを調査して状態を理解し、計画を考え、コードを作成する様子を確認します。

処理には数分かかる場合があります。その間に別の作業を進められることが、cloud agent の利点です。もうひとつの issue も割り当て、その後でアプリへの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

cloud agent に作業を分けて任せている間に、別のタスクに取り組めます。デザインチーム向けの関連ゲーム表示を cloud agent に割り当てます。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択して空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。

   ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

issue の最初のコメントに 👀 が表示されると、Copilot が作業を開始したことが分かります。

![issue に取り組んでいることを目の絵文字で示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼を処理しています。SWE と同様に作業を任せ、完了後にレビューできます。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] に issue を割り当て、非同期で処理させる方法を学びました。技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などを依頼できます。Cloud agent は MCP サーバーとカスタム指示も利用できます。前のモジュールではカスタム指示を確認しました。次は、カスタムエージェントを作成して使います。

このレッスンでは、コード生成環境のカスタマイズ、安全な操作、範囲の明確な issue の重要性、Copilot への issue の割り当ても確認しました。cloud agent は MCP サーバーを使うこともでき、前のモジュールで扱ったカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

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
