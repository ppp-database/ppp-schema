# ppp-schema — CLAUDE.md

PPP 共通データ仕様協議会が公開する共通データ仕様（JSON Schema）の原本リポジトリ。構成と用語集（enum）の考え方は `README.md` を参照。

**このリポジトリは GitHub で公開されている。** このファイルを含め、コミットするものに取引先名、個人情報、未公表の相談内容を書かない。

## 担当範囲
- このセッションの担当: `schemas/`・`parts/`・`enums/` の編集、生成スクリプトの実行、公開、`wordpress-plugin/` の保守
- 担当外（編集しない）:
  - `C:\Tools` — CSV → JSON 変換などのツール。ここで公開したスキーマを読み込んで使う
  - `C:\ppp-homepage` — ppp-database.org の記事本文
- ツールに影響する変更（属性名の変更、`x-lookups` など独自キーワードの仕様変更）は、このリポジトリで先に公開し、その後 `C:\Tools` 側で対応する。公開時に影響の内容をユーザーへ伝える

## 編集してよい場所
- 人間が編集する原本: `schemas/`・`parts/`・`enums/`
- 生成物: `docs/` 配下。直接編集しない（次の生成で上書きされる）。`docs/` だけに差分があるときは、誤って生成物を編集した可能性があるので、原本へ移してから再生成する

## 生成スクリプト
`schemas/` は `parts/` と `enums/` を `$ref` で参照している。どれを変更した場合も、次の4つをすべて実行する。一部だけ実行して公開が漏れた事故が過去に複数回ある。

```
cd C:\ppp-schema
python scripts/generate_enum_docs.py    # enums/   → docs/enums/   （WordPress 用語ページ）
python scripts/generate_parts_docs.py   # parts/   → docs/parts/   （WordPress 部品ページ）
python scripts/generate_docs.py         # schemas/ → docs/tables/  （WordPress モデルページ）
python scripts/generate_dist.py         # schemas/ → docs/schemas/ （$ref 展開済み。ツールが取得する）
```

条件付きで実行するもの:

| スクリプト | 実行する場面 |
|---|---|
| `generate_enum_excel.py` | enum を正式公開したとき。`docs/exports/enum.xlsx` を更新する。既存ファイルは `docs/exports/backups/{YYYYMMDD}_enum.xlsx` に自動でバックアップされる |
| `generate_index.py` | エンティティを追加・削除したとき。`docs/index.html` と `docs/schemas/index.html` を更新する。**OpenData は協議会の承認後まで一覧に載せないため、承認前に実行するときはユーザーに確認する** |

実行後は `git status` と `git diff` で、意図しない差分や漏れがないことを確認する。

## 公開手順
共通の流れ: 原本を編集 → 生成スクリプトを実行 → 差分を確認 → コミット＆プッシュ → GitHub Pages で公開される。

### 1. enum へのドラフト登録
新しい用語を、正式採用の前にドラフトとして公開する。対象: `enums/{Name}.schema.json`

1. `x-enumDescriptions` に用語と説明文を追加する（`enum` 配列にはまだ追加しない）
2. **同じ `$def` 内**の `x-draftTerms` に `{用語名: バッチラベル}` を追加する
   - バッチラベルは日付の文字列（例: `"20260905"`）。未レビューの依頼を区別するためのもので、WordPress 側の色分けに使う
3. 生成スクリプトを実行し、コミット＆プッシュする

```json
"x-draftTerms": {
  "新しい用語": "20260905"
}
```

### 2. ドラフトの正式公開
対象: `enums/{Name}.schema.json`

1. `$def` に `enum` 配列がある場合だけ、用語を配列に追加する
   - `enum` 配列あり = **制約あり列挙子**（例: BuildingComponent）。追加しないと値として使えない
   - `enum` 配列なし = **参考用列挙子**。`x-enumDescriptions` への記載だけでよい
2. `x-draftTerms` から用語を削除する。空になったらキーごと削除する
3. 説明文に `[ABC](20260905)` 形式の色付き指定があれば `ABC` に戻す
4. 生成スクリプトと `generate_enum_excel.py` を実行し、コミット＆プッシュする

### 3. parts の変更
対象: `parts/{Name}.schema.json`（`/spec/parts/{Name}/` ページに対応）。共通の流れに従う。

### 4. schemas の変更
対象: `schemas/{EntityType}/{EntityType}.schema.json` と `schemas/CommonParts.schema.json`。共通の流れに従う。

## 公開先
- スキーマ: `https://ppp-database.github.io/ppp-schema/schemas/{EntityType}.schema.json`
- WordPress: `docs/tables/`・`docs/enums/`・`docs/parts/` の JSON を、ショートコード（`[ppp-datamodel]`・`[ppp-enum]`・`[ppp-parts]`）で ppp-database.org に表示する。WordPress 側に最大1時間のキャッシュがある
- `C:\Tools` 側にも30分のキャッシュがある。すぐに確認するには `C:\Tools\data\schema_cache\` の該当ファイルを削除する

## Git
- リモート: `ppp-database/ppp-schema`、ブランチ: `master`。プッシュするとすぐに公開される
- `_export/` は WordPress のエクスポートの置き場。パスワードや個人情報を含み得るため、コミットしない
