# Proposal

## Why

`./fac assoc --osm-id` は、指定要素が保持スナップショットに未収録なら保留を記録しようとします。しかし保留の記録は既存のPlace recordを前提にしており、recordのない検索入力では `ERROR: place not found` で停止します。2026-11-28の麹町出張所・区民館の追加直後に実際に発生し、`WARNING` で「保留として記録しました」と表示したあとに失敗し、保留は保存されませんでした。

同じ理由で `--hold` もPlace recordのない検索入力では使えません。検索入力は先に追加し、OSM要素の収録はミラー更新を待つ運用なので、この組み合わせは例外ではなく通常の手順で起きます。

## What Changes

- `./fac assoc --hold` と、スナップショット未収録による自動保留を、Place recordのない検索入力でも記録できるようにします。保留エントリは`status: hold`、`reason`、`previous`、`human`を持ち、`data/places.jsonld`は変更しません。
- Place recordがある場合の挙動は変えません。OSM参照とWikidata参照の解除、カテゴリ判断の取り消し、UUIDと座標の維持は現在のとおりです。
- 実行結果の表示を、実際に保存した内容と一致させます。保存に失敗した経路で成功を示す`WARNING`を出しません。
- `docs/reference/cli.md` と `docs/reference/data-contracts.md` に、Place recordのない検索入力の保留を書きます。

## Capabilities

### New Capabilities

なし。

### Modified Capabilities

- `osm-maintenance`: 保留の要件へ、Place recordのない検索入力に保留を記録でき、recordを作らないことを追加します。

## Impact

- `src/fac_cli.py`（`_hold` のPlace record前提と、`assoc` の自動保留分岐）
- `docs/reference/cli.md`、`docs/reference/data-contracts.md`
- `tests/test_assoc.py`（Place recordのない `--hold`、Place recordのない自動保留、解除後にrecordが生成される経路）
- 既存データの移行はありません。判断記録と正本の形式は変わりません。
