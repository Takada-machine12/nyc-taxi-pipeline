# NYC TAXI パイプライン 設計メモ

- 作成日: 2026-11-28
- リポジトリ: nyc-taxi-pipeline (Gitフォルダ)

## 1. 目的

- Databricks Free Editionでメダリオンアーキテクチャ(Bronze→Silver→Gold)を構築する
- まず**素のノートブック**で各レイヤーの役割を理解し、その後**SDP化**してツールが自動化している差分を学ぶ(素sklearn→MLflowと同じ「素→ツール」の順)
- 本業と同じ構成(カタログ=データ単位、スキーマ=レイヤー単位)を写経し、現場で使える型にする

## 2. データソース

- NYC TLC イエロータクシー乗車記録(月次parquet)
  - 当初は数ヶ月分(例: 2026-01〜03)を取得。行数は月あたり数百万行
  - 取得ページ: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
- タクシーゾーン参照(CSV): taxi_zone_lookup.csv(ディメンション。Silverでジョイン)
- (将来) NY気象データを別ソースとして追加し、複数ソース合流を練習

Free Editionは外向きインターネット不可 → ローカルDL → Volume手アップロード(既存のSIGNATE時と同じ運用)

## 3. アーキテクチャ

### Workspace(Gitフォルダ)
```
nyc-taxi-pipeline/
 |- env/環境設定
 |- src/レイヤーごとのNB
 |- md/メモ
 |- README
```

### Catalog(UC)
```
nyc_taxi_pipeline/            ← カタログ(データ単位)
 |- nyc_taxi_bronze/          ← 素データ + Bronze TBL
 |    |- raw_data (Volume)    ← trips_transactions/(月次parquet), zones_mst/(CSV)
 |    |- trips (TBL)
 |    |- zones (TBL)
 |- nyc_taxi_silver/          ← Silver TBL
 |    |- trips (TBL)
 |- nyc_taxi_gold/            ← Gold TBL
      |- daily_zone_stats (TBL)
```

## 4. テーブル一覧

| スキーマ | テーブル | 内容 |
| --- | --- | --- |
| nyc_taxi_bronze | trips | 月次parquetの取り込み+取り込み日時付与。変換なし |
| nyc_taxi_silver | trips | クレンジング+ゾーン名ジョイン |
| nyc_taxi_gold | daily_zone_stats | 日次×ゾーンの集計 |

## 5. 層の定義(何をOKとするか)

### Bronze
- 素データをそのまま取り込み(parquetの型情報を保持。再計算可能な形)
- 取り込み日時カラム(_ingested_at)を付与するのみ
- クレンジング・集計・ジョインはしない

### Silver
- 欠損・異常値の処理: 運賃<=0、乗客数0、乗車時刻>=降車時刻、trip_distance<=0 は除外
- 型の明示変換(時刻系→timestamp、金額系→decimal)
- ゾーンID→ゾーン名のジョイン(PULocationID/DOLocationID)
- 重複排除(全カラム基準)
- 除外は基本「落とす」ではなく件数を数えて根拠を残す(学習目的)

### Gold
- 分析/学習用の集計: 日次×ゾーンごとの乗車回数・総売上・平均距離・平均tip率
- Goldから直接MLflow学習に繋げられる形(将来)

## 6. 進行ステップ

1. カタログ/スキーマ/Volume作成(コメント付き)
2. データDL(NYC TLC)→Volumeアップロード
3. 素のノートブックでBronze→Silver→Gold構築(src/)
4. 各層をSQLで検証(件数整合、null率、集計妥当性)
5. SDP化(Auto Loader+ストリーミングテーブル+expectations)
6. 素版とSDP版の結果一致確認
7. (将来) Goldテーブルを入力にMLflow学習 — ML側ロードマップと合流
