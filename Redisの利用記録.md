<!-- vim: set fileencoding=utf-8 : -->

# Redisの利用記録
ここでは下記を記載する。

- Redisの保持するデータ構造とコマンド
- Redisクライアント選定
- 実装サンプル
- （できれば）パフォーマンス調べ

## Redisの保持するデータ構造とコマンド

## Redisクライアント選定
有名所は下記2点
- [redigo](https://github.com/gomodule/redigo)
- [go-redis](https://github.com/go-redis/redis)

以上2点についてそれぞれを比較表を元に評価する。

|   |redigo|go-redis|
|---|---|---|
|Githubスター数|6.6k|7.0k|
|バージョン対応|   |   |
|コネクションプール|○|○|
|Redis Cluster対応|別ツール利用|○|
|Redis Sentinel対応|別ツール利用|○|

他の比較項目もまとめて記載すること

## 実装サンプル

