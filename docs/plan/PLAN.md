# Phase Plan — task-memory

## 目的

AI agent と人間のタスク状態を管理する CLI（tm）。状態・作業ログ・完了条件・開始条件を永続化し、JSON で文脈を復元できる。tm sync により複数 PC 間で同期する。

## Phase 一覧

いずれも既存の履歴・文書からの再構成である。

| Phase | 内容 | 状態 |
|---|---|---|
| Phase 1（再構成） | タスク管理中核 | 完了 |
| Phase 2（再構成） | agent 運用の統制機能（order・review・blocked + gate） | 完了 |
| Phase 3（再構成） | 複数 PC 同期の実用化 | 一区切り済み |

## 現在の Phase

Phase 3 は v0.6.1 で一区切り済み。現在は「次版へ向けた小規模タスク蓄積」の段階。

## 現在の Phase の完了条件

- 次版タスク群（TASK-21 / 23 / 24 / 25）が dev に取り込まれていること
- 次版 changelog の切り出し（release-prep）が済んでいること

## 次の Phase への残件

- 上記の取り込み後に行う次版リリースの判定

## 根拠（参照したプロジェクト文書）

- README.md
- docs/changelog/（v0.6.1 までの履歴）
- docs/design/、docs/update/
- package.json（version 0.6.1）
- タスク記録（TASK-21 / 23 / 24 / 25）
