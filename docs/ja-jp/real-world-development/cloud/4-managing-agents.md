---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善や機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

GitHub.com の[エージェントページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。この Mission control では、オープンなプルリクエスト (PR) があるエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、エージェントページで cloud agent のタスクを監視し、進行中のセッションに機能追加を依頼します。

## シナリオ

エージェントに高コントラストモードの実装を割り当てた後、チームはライトモードも追加したいと考えました。すでにサイトのスタイルと切り替え機能を更新しているため、高コントラストに加えてライトモードも追加するようエージェントに指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の一覧にあるタスクを確認します。たとえば、コードのドキュメント更新、ゲームを変更する API の生成、Web サイトへの高コントラストモードの追加など、割り当てたタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクを完了するための各種操作などが含まれます。

> [!NOTE]
> 表示される手順は、作業の状態や Copilot が選んだ方法によって異なります。

4. 右側の PR パネルも確認します。PR と変更されたファイルを確認して、作業を監視できます。

## cloud agent に追加の指示を送る

高コントラストモードの作業中に、ライトモードの切り替え機能も追加するよう Copilot に依頼します。

1. 高コントラストモードに関するセッションを選択します。表示されるタイトルは Copilot が付けた名前や作業状態によって異なります。

   ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業が始まったことを示すメッセージが表示されるまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot の作業中にセッションへ指示を送るダイアログを示すエージェントページのスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業計画に組み込むことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。送信時に進行中だった手順を終えた後、新しい依頼を作業の流れに追加します。完了まで数分かかることがあります。その間に、これまで学んだことを振り返ってください。

## まとめと次のステップ

Copilot agents ページを使って、cloud agent の作業を監視し、指示する方法を学びました。アクティブなタスクと完了したタスクを追跡し、実行内容をレビューして、進行中のセッションに追加の指示を送れます。このレッスンでは、Mission control を使った監視と、進行中のセッションへの機能追加の依頼を行いました。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成したプルリクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
