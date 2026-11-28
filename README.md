# NYC TAXI Data PipeLine

## 1.概要
- NY cityのタクシー乗車記録のデータパイプラインを構築

## 2.アーキテクチャ
### WorkSpace
```
nyc-taxi-pipeline/
 |- env/環境設定
 |- src/レイヤーごとのNB
 |- md/メモ
 |- README
```
### Catalog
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