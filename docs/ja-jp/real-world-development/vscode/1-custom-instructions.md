---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときはコンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に伝えておくべき背景情報がある場合は、そのコンテキストにアクセスできるようにします。[指示ファイル][instruction-files]を使うと、コード生成の指針を Copilot に伝えられます。

この演習では、リポジトリのカスタム指示とパスに応じた指示ファイルが Copilot に届く仕組みを確認し、現在の指示でフィルター用の出版社データヘルパーを生成します。その後、`.github/copilot-instructions.md` にリポジトリ全体に適用する規約を追加して同じプロンプトを再実行し、生成コードの変化を確認します。最後に指示と最初のフィルター実装を `main` にコミットし、次の演習で新しい指示を使えるようにします。

> [!CAUTION]
> 生成コードは、設定した規約と異なる場合があります。Copilot の動作は確率的です。この演習では、指示の更新後に動作がどのように変わるかを確認します。出力を一字一句一致させることが目的ではありません。

## 指示ファイル

### シナリオ

Tailspin Toys には開発方法に関するガイドラインがあります。

- データレイヤーには必ずユニットテストを用意します。
- UI はダークモードにし、現代的な見た目にします。
- コードのドキュメントには TSDoc コメントを使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使い、Copilot がこれらの規約に沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示は、コーディングスタイルや要件などのコンテキストを Copilot に伝える機能です。規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体、または特定のファイルやタスクを対象にできます。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の指示ファイルです。技術スタック、プロジェクトの概要、ベストプラクティスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語 (TypeScript や Astro など)、ファイルの種類、または UI コンポーネントやユニットテストの作成などのタスクに対する指針を記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの規格に基づく指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルを作成する方法に唯一の正解はありません。プロジェクトの例を参考に、次の方針から始めてください。

- `copilot-instructions.md` には、構築中のもの、プロジェクト構成、全体的なコーディング規約など、プロジェクト全般の指針を記載します。
- `*.instructions.md` には、ユニットテスト、Astro コンポーネント、データレイヤーなど特定のファイルやタスクに対する指示を記載します。
- 自然な言葉で明確に書き、よいコードと避けるべきコードの例を示します。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意します。このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの指示があります。Copilot に指示ファイルを生成させることもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、操作は環境によって異なります。テンプレートや出発点を探すには、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトの指示ファイルを確認する

プロジェクトには、全体に適用される `copilot-instructions.md` と、タスクごとの `*.instructions.md` が用意されています。GitHub Web UI またはエディターで確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も、Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データレイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、リポジトリルートからの glob で適用対象を指定します。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
5. このプロジェクトのユニットテスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を確認します。他の指示ファイル (`unit-tests.instructions.md` など) やプロジェクトのファイルへのリンクがあります。パスはリポジトリルートではなく、その指示ファイルを基準とします。

> [!NOTE]
> `.github/copilot-instructions.md` の **Code formatting requirements** にはコーディング規約が記載されていますが、コード内のドキュメントに関する規則はまだありません。次に TSDoc コメントとファイルヘッダーの規則を追加します。

## 変更用ブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なるため、該当する手順で説明します。

まず現在の指示のままプロンプトを送信し、指示を更新してから同じプロンプトを再送信します。

1. 前の演習で開いたエディタータブを閉じ、Copilot に必要なコンテキストだけを残します。
2. `src/lib/publishers.ts` を開き、ヘルパーを配置する場所を示します。
3. Chat ビューのエージェント選択欄で **Agent** を選び、ファイルの変更を許可します。

   ![Chat ビューのエージェント選択欄を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べ、ヘルパーファイルとテストなどにコードの変更を適用します。
6. 提案されたヘルパーが、型付きの出版社配列を返し、最初の引数として `db` クライアントを受け取ることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 生成コードには TSDoc コメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントが追加される場合があります。その場合も問題ありません。指示を更新した後に動作が一貫するかを確認することが目的です。

## リポジトリ全体に適用する規約を追加する

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。ここには既存のコーディング規約がありますが、コード内ドキュメントの規則はありません。
3. 既存の規約の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体に適用する指示は `.github/copilot-instructions.md` に、言語やファイルの種類、タスクに特化した指示は `*.instructions.md` に記載できます。TSDoc コメントのようなプロジェクト全体の規約には、リポジトリレベルのファイルが適しています。

## 同じプロンプトを再送信して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をリセットします。
2. `src/lib/publishers.ts` を選択し、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 生成ファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys のクラウドファンディングプラットフォーム向けの出版社データアクセスヘルパーです。
    * データベースから出版社情報を取得する関数を提供します。
    */
   ```

5. 関数に次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * すべての出版社の ID と名前を含む一覧を返します。
    *
    * @param db - Drizzle データベースクライアントです。
    * @returns 出版社オブジェクトの配列に解決される Promise です。
    */
   ```

新しい規約を Copilot に伝え、次の演習で使う実際のコードに適用しました。

## 指示とブランチをコミットしてプッシュする

指示ファイルも、ほかのリポジトリアセットと同様にソース管理します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
2. 次のコマンドで指示とヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. 指示の変更とヘルパーの基礎実装をステージしてコミットします。`git status` に追加の更新 (テストなど) が表示される場合は、それらも追加します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の更新 (テストなど) が表示される場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

プッシュしたブランチから PR を作成し、バックログにあるドキュメント規約の issue に関連付けます。GitHub ツールを使える Copilot に、issue を探して PR を作成し、マージを依頼します。

> [!NOTE]
> この演習では、Copilot が初めて GitHub 上で操作します。プロジェクトテンプレートでは GitHub ツールがすでに設定されているため、追加設定は不要です。初回の利用時に VS Code からサインインを求められた場合は、案内に従ってください。この接続方式 (Model Context Protocol) は後の演習で扱います。

1. Codespace の Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択欄で **Agent** が選ばれていることを確認します。
3. 次のように依頼し、指示の変更と出版社ヘルパーの両方を説明する PR を現在のブランチから作成します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. GitHub の操作を許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージしてローカルブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェルコマンドの実行を許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援を受けて PR を作成し、マージしました。

## まとめと次のステップ

この演習では、既存の指示でコード生成プロンプトを送り、リポジトリ全体の規約を `.github/copilot-instructions.md` に追加し、同じプロンプトを再送信して生成コードの変化を確認しました。指示と出版社ヘルパーの基礎実装を `main` にコミットし、次の演習で使えるようにしました。

次は [エージェントモード][next-lesson]で指示を適用し、コードベース全体にわたる新機能を実装します。

## リソース

- [GitHub Copilot のカスタム指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示をよりよく書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
