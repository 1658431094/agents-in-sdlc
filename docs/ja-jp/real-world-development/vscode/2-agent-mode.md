---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、複数のファイルを変更し、テストを実行する必要があることがよくあります。開発者は通常、必要なファイルを探して変更し、テストを実行し、問題をデバッグし、更新漏れのファイルを見つけて再び変更します。作業は続きます。

Copilot エージェントモードを使うと、IDE の中でより自律的に作業できます。開発者のように既存のプロジェクト構成を調べ、必要な変更を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。エージェントモードでサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途向けです。エージェントモードは IDE 内で動作し、すばやいフィードバックと対話を可能にします。cloud agent はチームメンバーのように非同期で作業し、issue とプルリクエストを通じてやりとりします。

この演習では、Copilot エージェントモードでプロジェクトを調べて関連ファイルを見つけ、UI とデータレイヤーにまたがる機能を実装し、マージ前に変更とテストをレビューする方法を学びます。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと発行元で絞り込めるようにします。前の演習では出版社ヘルパーを追加しました。今回は Copilot エージェントモードで残りのデータレイヤー、UI、テストを実装します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。これは開発者をテーマにしたボードゲームのクラウドファンディングサイトです。単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接クエリします。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな処理には標準 DOM API を使う小規模な Astro `<script>` を使います。

### Web サイトを起動する

`npm run dev` タスクで Astro 開発サーバーを起動できます。

1. Codespace に戻ります。前の演習の後なので、`main` にいるはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された `http://localhost:4321` を選択してサイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace の Web サーバーに接続するプライベートトンネルです。

ホームページには、タイトル、画像、説明とともにボードゲームが一覧表示されます。ゲームを選択すると、タイトル、説明、発行元、カテゴリなどを示す詳細ページが開きます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。該当する手順で説明します。

テンプレートからプロジェクトを作成すると、GitHub issue のバックログも自動的に作成されています。Copilot に項目を表示してもらいます。

1. Chat ビューのエージェント選択欄で **Agent** を選びます。エージェントは複数ファイルにまたがる変更を計画・実装し、ターミナルコマンドやツールを実行します。
2. 使用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このモデルを特に推奨する意図はありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、提案の一貫性を高める目的で手順に含めています。LLM は確率的に動作するため、例と異なる提案が出る場合がありますが、正常な動作です。

> [!NOTE]
> Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信して、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、issue 一覧を取得するコマンドを実行します。
5. Copilot が作成した一覧と優先順位を確認します。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、作業のコンテキストを与える指示ファイルを確認します。サイトの機能追加の方針を記載する [ユーザーインターフェイス (UI) の指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャの概要、コンポーネント設計・テスト容易性・アクセシビリティの原則、Astro・Tailwind CSS・Drizzle の指示ファイルへのリンクを確認します。

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所を基準とするため、指示を再利用し、大きな内容を小さなファイルに分け、例やテンプレートを示せます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の 3 つの変更が必要です。

- データレイヤー (`src/lib/`) の残りのフィルター処理を追加または調整する。
- フィルターの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

コードをマージする前にテストを実行し、成功する必要があります。Copilot エージェントモードに実装を依頼します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions** の順に選択し、指示ファイルとして **ui** を選びます。

   ![UI 指示ファイルを選択する画面の例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択欄で **Agent** が選ばれていることを確認します。

   ![Chat ビューのエージェント選択欄を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログ内の関連 issue に基づいて、次のプロンプトを Copilot に送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データレイヤー、UI、テストを見つけて変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトファイルを調べる様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot がプロジェクトを調べ、ファイルを変更してテストを実行するため、数分かかる場合があります。作業中はエディターに **Keep** と **Undo** が表示されることがあります。完了後にすべての変更に対する選択肢が表示されるため、作業中に選ぶ必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat でテスト実行の確認を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. Copilot はコード生成とテストを繰り返します。途中で待ち時間が発生したり、テストが失敗したりしても、エラーがなくなるまで作業を続けます。

   ![Copilot エージェントモードの完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成コードに問題がないか確認します。

> [!CAUTION]
> Copilot を含む AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新機能を試します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェントモードで Tailspin Toys に機能を追加しました。UI とデータレイヤーにまたがる機能の実装、関連ファイルの特定と協調した変更、マージ前の変更とテストのレビューを学びました。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### 追加の演習: ページネーションを実装する

ゲーム一覧が増えた場合に備え、Copilot にページネーションの実装を依頼します。既存の指示ファイルを使い、ページサイズを利用者が選べるようにするか固定値にするかを決め、望む実装に必要な情報をプロンプトに含めます。必要に応じて Copilot に追加の指示やコンテキストを送り、反復して改善してください。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
