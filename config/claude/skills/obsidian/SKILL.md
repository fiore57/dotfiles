---
name: obsidian
description: 作業中に得た知識や知見をObsidianのInboxに記録する
disable-model-invocation: true
---

## 保存先

- `/mnt/c/Users/fiore/obsidian_vault/00_Inbox/`

## ファイル名

- `YYYY-MM-DD-<タイトル>.md`（日付は `date +%F` で取得する）
- タイトルに `\ / : * ? " < > | # ^ [ ]` は使わない
- 同名のファイルがあれば上書きせず、末尾に `-2`, `-3` を付ける

## 中身

```markdown
---
created: YYYY-MM-DD
aliases:
---

## 見出し

本文
```

- 見出しはh2（`##`）から始める（h1は使わない）
- 再利用可能な知識として整理する
- 不確かな情報はその旨を明記する
- 機密情報や認証情報は記録しない
- 保存後はファイル名と内容の概要を報告する
- 常体で、箇条書きなど構造化を意識してまとめる
