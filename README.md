# dinner-planner

冷蔵庫の在庫と過去の献立記録から、夕飯を5案出す Claude Code のスキル(プラグイン)。

## インストール

Claude Code で次を実行する。

```
/plugin marketplace add oie-rikuto/dinner-planner
/plugin install dinner-planner@oie-rikuto
```

「今日の夕飯どうしよう」と話しかけるか、`/dinner-planner:dinner-planner` で呼び出す。

## プロフィールの設定

アレルギーがある場合は、最初の献立を頼むときに必ず伝える。

ファイルで管理する場合は、[profile.example.md](skills/dinner-planner/profile.example.md) を `~/.claude/dinner-planner/profile.md` にコピーして記入する。

夕飯ノートは、ドキュメント機能が無い環境では `~/.claude/dinner-planner/夕飯ノート.md` に保存される。どちらもプラグインの外にあるので、更新しても消えない。

## ライセンス

[MIT](LICENSE)
