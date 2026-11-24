# 次期バージョン（未リリース）

## New Features

- `tm n` を `tm new` のエイリアスとして追加。README に "not yet impl" と記載されていた `tm n <summary>` が `tm new <summary>` と同一に動作するようになった (TASK-21)

## Bug Fixes

（変更内容をここに記載）

## Changes

（変更内容をここに記載）

## Performance

（変更内容をここに記載）

## Refactoring

（変更内容をここに記載）

## Repository Management

（変更内容をここに記載）

## Internal Improvements

- PR #49 / PR #53 由来の syncDir 回帰テスト3件（相対remote URL保持・insteadOfエイリアス不変・相対symlink保持）の `[covers:]` タグに対応する条件を `test/design/cross-platform-sync-dir.toml` へ追加し、verify-conditions.py の dangling tag (FAIL 3件) を解消。あわせて相対remote URL保持テストへ明示 pushurl の書き換えケースを追加 (TASK-23)

- `isRelativeLocalPathUrl` の scp形式（host:path）・~始まり除外分岐を `test/design/cross-platform-sync-dir.toml` の relative-remote-url 条件へ追加し、移行時に書き換えないことを検証するテストを `test/syncDir.test.ts` へ追加 (TASK-25)

## Known Issues

（変更内容をここに記載）
