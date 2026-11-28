# Tasks

## 1. Place recordのない保留を記録する

- [x] 1.1 `src/fac_cli.py`の`_hold`からPlace recordの必須前提を外し、recordの有無で`data/places.jsonld`の書き込みを分ける。`tests/test_assoc.py`にPlace recordのない`--hold`のテストを追加し、判断記録に`status: hold`と`previous: null`が残り、`data/places.jsonld`が変わらないことを確かめる
- [x] 1.2 Place recordのない検索入力で、スナップショット未収録の要素を`--osm-id`に指定するテストを追加する。終了コード0、`data/osm-decisions.json`の`previous`が指定要素、`data/places.jsonld`にrecordが増えないことを確かめる
- [x] 1.3 Place recordのない保留を`--osm-id`で解除するテストを追加する。保留が人の判断に置き換わり、`data/places.jsonld`にOSM参照付きのrecordができることを確かめる

## 2. 表示と保存結果を一致させる

- [x] 2.1 自動保留の`WARNING`を`_hold`の完了後に出すよう`src/fac_cli.py`を直す。保存に失敗したときに成功を示す`WARNING`が出ないことを、`_hold`が例外を送出するテストで確かめる
- [x] 2.2 `python3 -m unittest discover -s tests -v`を実行し、既存の`--hold`と自動保留のテストがすべて通ることを確かめる

## 3. ドキュメントを更新する

- [x] 3.1 `docs/reference/cli.md`に、Place recordのない検索入力でも`--hold`と自動保留が使え、`data/places.jsonld`にrecordを作らないことを書く。記載したコマンドを実際に実行して、書いたとおりに動くことを確かめる
- [x] 3.2 `docs/reference/data-contracts.md`の`status: hold`の説明に、Place recordのない検索入力の保留と、解除でrecordが作られることを書く

## 4. 統合の確認

- [x] 4.1 `python3 -m src.facility_data validate .`、`./fac jsonld-validate data/places.jsonld`、`./fac jsonld-validate --published site/dataset.jsonld`を実行し、すべて成功することを確かめる
