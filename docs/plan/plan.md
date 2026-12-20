# Phase Plan — task-memory

## 目的

AI agent と人間のタスク状態を管理する CLI（tm）。状態・作業ログ（body）・完了条件（goal）・開始条件（gate 付き blocked）を永続化し、JSON 出力で文脈を復元できる。tm sync により git repo 経由で複数 PC 間で同期する。

## この文書の位置づけ

この文書はプロジェクトの全 Phase（過去・現在・将来）を管理する記録である。各 Phase に状態・完了条件・根拠または残件を持ち、Phase の前進に合わせて更新する。Phase 構成はいずれも既存の履歴・文書からの再構成である（プロジェクト自身による Phase 定義の記録は無い）。

## Phase 1（再構成）: タスク管理の中核

- 状態: 完了
- 完了条件: new / list / update / get / finish と状態の永続化が揃うこと
- 根拠: docs/design/（init ほか）、中核コマンドの実装済み状態

## Phase 2（再構成）: agent 運用の統制機能

- 状態: 完了
- 完了条件: order、review、blocked + gate、テスト隔離が揃い、agent 向け運用ルールが定義されていること
- 根拠: docs/design/（order、review、blocked、test-isolation）、docs/usage/agent-guide.md（goal 必須・blocked と gate の使い分け等の運用ルール）

## Phase 3（再構成）: 複数 PC 同期の実用化

- 状態: 完了（v0.6.1 で一区切り）
- 完了条件: sync の初回セットアップ、同期ディレクトリの OS 標準パス移行、monorepo / CODING_AGENT_ROOT 対応がリリースされること
- 根拠: docs/changelog/v0.6.1.md — 同期ディレクトリ移行（TASK-8）、sync の bug fix 群（TASK-12 / 13 / 22）、order 重複解消の一本化（TASK-9）を収録してリリース済み

## Phase 4（再構成）: 次版へ向けた小規模タスク蓄積と次版リリース

- 状態: 進行中
- 完了条件: 次版タスク群が dev に取り込まれ、docs/changelog/unreleased.md が次版 changelog へ切り出される（release-prep）こと
- 根拠（到達点）: unreleased.md に TASK-21（`tm n` エイリアス追加）と TASK-23（syncDir 回帰テストの条件書対応）が次版分として積まれている
- 残件: TASK-24（文書修正、PR #57）の取り込み、TASK-25（scp tilde URL のテスト、PR #56）の取り込み、その後の release-prep と次版リリースの実施

## 根拠（参照したプロジェクト文書）

- README.md / CLAUDE.md
- docs/changelog/（v0.6.1、unreleased）
- docs/design/（init、order、review、blocked、sync-setup、test-isolation）
- docs/usage/agent-guide.md
- PR #56 / #57
