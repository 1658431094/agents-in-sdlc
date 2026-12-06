---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot にドキュメントの追加、関連ゲーム機能の実装、ハイコントラストとライトモードを含むアクセシビリティ機能の作成を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送って改善しましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チームのレビューを有効にする前に、Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能の変更を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期に、監視を受けずにタスクを実行するため、安全性を保つ制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みできるのは作業に使うブランチだけです。
- Cloud agent は GitHub Actions 内に一時的な専用環境を作成して実行されます。
- GitHub Actions ワークフローを実行するには、人間の承認が必要です。
- MCP サーバーを含む外部リソースへの[アクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、コードにドキュメントを追加した最初の Copilot cloud agent のプルリクエスト (PR) を、GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。Copilot は MCP サーバーへの接続を含む外部リソースへのアクセスを既定で制限されているため、これは**想定された動作**です。必要であれば、[Copilot cloud agent のファイアウォールを設定または無効化][agent-firewall]できます。

1. 新しいブラウザータブで github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が表示されます。作業が完了するまで待ちます。数分かかることがあるため、休憩したり、これまでに学んだことを振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選択して変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 追加された TSDoc コメントやその他のドキュメントを確認します。変更内容は状況によって異なります。演習 2 で確認した指示ファイルに基づく TSDoc コメント、TypeScript 規約、ファイルヘッダーに注目します。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちであることを示すインジケーターを確認します。
8. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録され、単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR のコメントやコードのインラインコメントで、チームメンバーと同様に **@copilot** をメンションして変更を依頼できます。Copilot はコメントを確認し、対応する別のセッションを開始します。結果は確率的に変わるため、依頼内容を一律には指定できません。たとえば、各コードファイルに役割を説明するヘッダーコメントを追加する、TypeScript と Astro ファイルに TSDoc コメントを追加する、Astro アプリの構成を説明する README を作成する、といった依頼ができます。

1. これらの例などを使い、生成されたドキュメントに変更を依頼するコメントを追加し、他のユーザーと同じように **@copilot** をメンションします。
2. **View Session** を選んで Copilot の作業を確認します。Copilot は更新用の新しいセッションを始めます。
3. **Back to pull request** を選ぶと PR に戻れます。

   ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が終わったら、PR に新しいコミットがあることを確認します。
5. **Files changed** タブで変更をレビューします。

納得できるまで改善を繰り返します。準備ができたらドラフト PR をレビュー可能な状態にして、`main` ブランチにマージします。

   ![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選んで、生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローが承認待ちであることを示すインジケーターを確認します。
8. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが登録され、単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかる場合があります。
9. **任意:** Copilot が作成したブランチに切り替え、Codespace で関連ゲーム機能を手動テストできます。`<branch-name>` を Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えて、Codespace のターミナルで次を実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

関連ゲーム機能が実装されました。PR の **Conversation** タブにコメントを追加すれば、関連ゲームの表示件数や、後から指示に追加したファイルヘッダー・TSDoc コメントについて、Copilot に変更を依頼できます。Copilot はコメントを確認して新しいセッションを始めます。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用のカスタムエージェントで実装した機能を確認します。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 で追加依頼したライトモードの両方が含まれるはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が表示されます。作業が完了するまで数分待ちます。

4. **Files changed** タブを選択して、次の点を中心に実装をレビューします。
   - モード切り替え用の UI コンポーネント
   - 利用者の設定を保存する local storage
   - ハイコントラストとライトモードの CSS またはスタイル
   - ARIA ラベル、キーボード操作などのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript
5. 内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローが承認待ちであることを示すインジケーターを確認します。
8. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録され、単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかる場合があります。
10. **任意:** Copilot が作成したブランチに Codespace で切り替えて機能を手動テストします。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリを起動し、ハイコントラストとライトモードのトグルが期待どおりに動作し、ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティ用カスタムエージェントは、ガイドラインに沿った機能実装を支援しました。改善点があれば、前の PR と同様にコメントで **@copilot** をメンションして変更を依頼できます。

## 任意の演習: さらにタスクを委任する

実際のバックログ項目をエージェントに任せ、自分は別の作業を続けることで、cloud agent の活用に慣れましょう。リポジトリに追加の issue を作り、Copilot に割り当てます。たとえば、ゲーム詳細ページの支援者向け問い合わせフォーム、ゲーム一覧のページネーション、データアクセスヘルパーの入力検証とエラー処理などを依頼できます。

## まとめ

Cloud agent のハーネスを完了しました。カスタム指示ファイルを確認し、Copilot cloud agent に issue を割り当て、環境のセットアップ、計画、非同期の実行を観察しました。アクセシビリティ用カスタムエージェントでハイコントラストとライトモードを追加し、Copilot agents ページからセッションを監視して方向付けました。最後に、PR で **@copilot** をメンションして変更を依頼し、ワークフローを承認しながらレビューを反復しました。

## 振り返りと次のステップ

Cloud agent のハーネスは完了です。ほかのハーネスでは、ここで学んだ内容を別の環境で応用できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェントモードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan、Autopilot、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルからレビュー済みの変更を 2 つリリースします。

自分のリポジトリでは、リファクタリングやテスト範囲の issue を cloud agent に割り当てたり、別分野のカスタムエージェントを作ったり、異なる技術スタック向けに `copilot-setup-steps.yml` を設定したりしてみてください。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
