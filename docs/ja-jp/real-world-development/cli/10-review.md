---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、参考情報を振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連の開発作業を進めました。具体的には、Codespace を準備して Copilot CLI をインストールし、プロジェクトを確認して登録済みのフィルター機能の issue を見つけました。星評価を追加して転送されたブラウザーで確認し、最初のプルリクエスト (PR) を手動でマージしました。さらに、Plan モードでフィルター機能の方針を決め、Autopilot モードで構築し、Interactive モードでレビューしました。

カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズしてユニットテスト、lint、型チェックを実行しました。Playwright Model Context Protocol (MCP) サーバーを追加して実際のブラウザーでフィルター機能を確認し、品質保証 (QA) カスタムエージェントで要件、テスト範囲、スキルの結果、ブラウザーでの根拠を確認しました。最後に、フィルター機能の変更全体をレビューして Agent Merge を許可し、コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認しました。

## リリースした内容

このワークショップでは、更新済みの `main` からそれぞれブランチを作り、2 つの PR を完成させました。

1. **星評価:** 既存の `starRating` と、評価がない場合の状態をゲームカードに表示します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズして QA プロファイルと関連テストを追加します。

フィルター機能を計画して PR を作成するまで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP を通じた Copilot のブラウザー操作を使ってコードを確認しました。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、カスタマイズした形式で結果を報告しました。QA はこれらの結果と要件、テスト範囲のレビューをまとめて PR の確認を支援しました。

新しいテストは、実際に不足しているテスト範囲を補うものである必要があります。QA の実行で追加テストが不要と判断される場合もあります。マージを許可する前にコードと根拠をレビューし、変更後は影響を受ける検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業結果を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。会話をまたいでカスタマイズを再利用し、チームのニーズに合わせて調整できます。指示は規約を定め、スキルは繰り返し行う作業を説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけではなく、実際の変更とツールの結果を確認してください。

タスクに合わせて **モードとモデル** を選びます。構築前に方針を検討するには **Plan**、範囲を絞った変更を自分で確認しながら進めるには **Interactive**、明確なタスクを任せるには **Autopilot** を使います。日常的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラと同じくらい、コンテキストも重要です。何を、なぜ、どのように作るかを明確にすると、出力が大きく変わります。

## さらに試す

基本的なワークフローを学びました。次の CLI 機能も試せます。

- `/review` でコードレビューエージェントに変更を分析してもらう。
- `/rubber-duck` で問題を相談し、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して調整する。
- `/worktree` で別のタスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送信する。

## 次のステップ

どのツールも、使い続けることで活用方法が身につきます。本番コード、趣味のコード、長年作りたいと思っていた小さなアプリなどで試し、学んだことをチームで共有しましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張するには、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境での利用方法を学ぶには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
