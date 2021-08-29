## はじめに
AWS で使用できるデータベースの種類をまとめます。

## ８種類
* リレーショナル
    * よく見るやつ。表形式（行志向）で、関連があるデータを扱う。
    * Amazon Aurora | Amazon RDS | Amazon Redshift
* キーバリュー
    * キーとバリューの組み合わせ。単純なため、速くて分散しやすい
    * Amazon DynamoDB
* インメモリ
    * メモリを利用しているため、高速。
    * Amazon ElastiCache for Memcached | Amazon ElastiCache for Redis
* ドキュメント
    * JSON/XML
    * Amazon DocumentDB (MongoDB 互換)
* ワイドカラム
    * 列志向（キーの中に列。列の中に行。）
    * Amazon Keyspaces (Apache Cassandra 向け)
* グラフ
    * ノード（プロパティを持つ）がエッジで結合されたような構造
    * Amazon Neptune
* 時系列
    * 時間とともに変化する値を集約、可視化する
    * Amazon Timestream
* 台帳
    * 銀行など
    * Amazon QLDB


## 参考サイト
https://aws.amazon.com/jp/products/databases/
