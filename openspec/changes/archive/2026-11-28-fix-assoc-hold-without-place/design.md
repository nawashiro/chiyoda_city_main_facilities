# Design

## Context

`src/fac_cli.py`の`_hold`は、検索入力を確認したあとに`data/places.jsonld`から`urn:uuid:<query_id>`のPlace recordを探し、無ければ`place not found`で停止します。保持スナップショット未収録の自動保留も同じ`_hold`を呼ぶため、Place recordのない検索入力では保留を保存できません。2026-11-28の麹町出張所・区民館では、この停止の前に`WARNING`を出しており、「保留として記録しました」と表示しながら実際には何も保存されませんでした。

検索入力は`inputs/facilities.json`に先に追加し、OSM要素の収録はミラー更新を待つ運用です。したがってPlace recordのない検索入力は例外的な入力ではなく、`assoc`の通常の対象です。既存の判断記録と正本の形式は変えません。

## Goals / Non-Goals

**Goals:**

- Place recordのない検索入力でも保留と自動保留を保存できるようにする
- 表示と保存結果を一致させ、保存しなかった経路で成功を示さない
- Place recordのある場合の既存の挙動を変えない

**Non-Goals:**

- 保留の解除経路の追加（既存の`--osm-id`と`--choice none`だけを使う）
- `data/places.jsonld`のスキーマや判断記録の形式の変更
- 月次更新側の保留判定の変更

## Decisions

### `_hold` のPlace record依存を外し、recordの有無で書き込み先を分ける

`_hold`はPlace recordを任意として扱います。recordがあれば、OSM参照を外し、カテゴリ判断を取り消し、`data/places.jsonld`を書き換えます。recordがなければ、`previous`には呼び出し元が渡した値（自動保留なら指定要素、`--hold`なら`None`）を使い、判断記録だけを保存します。`data/places.jsonld`は読み込むだけで書き換えません。

record不在を`previous=None`として扱う案は採りません。自動保留では指定要素を`previous`に残すことが、ミラー更新後に同じ`--osm-id`で再実行する手掛かりになるためです。

### 判定記録の検証は書き込み前にまとめて行う

`validate_hold`は`previous`が型付きOSM IDか`None`かだけを見るため、Place recordの有無に関係なく使えます。編集者の取得、`human`の作成、カテゴリ判断の検証をすべて書き込み前に行い、途中で失敗した場合に判断記録だけが更新される状態を避けます。

### Place recordを書き換えない経路では `data/places.jsonld` を書かない

recordのない検索入力で`_hold`が`data/places.jsonld`を読み書きすると、内容が同じでも最終更新時刻と差分確認の対象が増えます。recordの有無で書き込みを分け、判断記録だけを更新します。

### `WARNING` は保存の成功後に出す

自動保留の`WARNING`を`_hold`の呼び出し前に出していたため、保存が失敗すると成功を示す文言だけが残りました。`_hold`を先に完了させ、成功後に`WARNING`を出します。失敗時は既存の`ERROR`だけを出します。

## Risks / Trade-offs

- [保留だけが保存され、公開物には何も現れない] → `./fac category review`の`held`に理由つきで出る。`docs/reference/cli.md`と`docs/reference/data-contracts.md`に、recordのない保留と解除方法を書く
- [recordのない保留を解除したときのrecord生成を見落とす] → `--osm-id`の確定は`apply_decisions`がrecordを作るため、解除後のビルドで公開recordが増えることをテストで確かめる
- [Place recordのある保留の挙動が変わる] → `_hold`のrecordあり経路は現在の処理をそのまま残し、既存テストで確認する

## Migration Plan

1. `_hold`のPlace record前提を外し、自動保留の表示順を直す
2. テストとdocsを更新する
3. 既存データの移行はない。保存済みの判断記録はそのまま読める
4. ロールバックは変更を含むコミットを戻すだけ。判断記録の形式は変わらない

## Open Questions

なし。
