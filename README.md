# dinner-planner

冷蔵庫の在庫と過去の献立記録から、夕飯を5案出すスキル。

## インストール

1. [dinner-planner.skill](dinner-planner.skill) をダウンロードする。
2. Claude のスキル設定からアップロードする(組織の設定によっては使えません)。

Claude Code では、ファイルを展開して `~/.claude/skills/` に置く。

```sh
unzip dinner-planner.skill -d ~/.claude/skills/
```

## プロフィールの設定

人数、アレルギー、調理器具などは、初回に Claude に伝えて「夕飯ノート」のプロフィール欄に記録してもらう。

アレルギーがある場合は、最初の献立を頼むときに必ず伝える。

ファイルで管理する場合は、インストール先の `profile.example.md` を `profile.md` にコピーして記入する。`profile.md` は公開しないこと。
