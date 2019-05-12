# インスタンスとSpannerの構成関係
## 構成パラメータ
- インスタンスの構成(**構築後変更不可**)
- ノード数(構築後変更可能)

### インスタンスの構成(**構築後変更不可**)
#### マルチリージョン
  - Spanner特有の外部整合性を利用できる
  - 2つの読み書きレプリカリージョンが存在し、どちらかがリーダーレプリカをもつ、リーダレプリカに障害があると別リージョンのレプリカがリーダレプリカになる。
  - 読み取り専用レプリカリージョンには、読み取り専用レプリカがいっぱいいる
  - ウィットネスレプリカリージョンは投票にだけ参加するウィットネスレプリカがいる。
#### リージョン
  - 3つの読み書きレプリカのみが存在する構成
### ノード数(構築後変更可能)
 - 1ノードあたりの容量制限は2TB
 - ノードを増やすとCPUとRAMが増えるので性能が向上、ただし、レプリカ数は変更できない
 - Spaneerのサーバ台数 = レプリカ数 x ノード数

# スキーマ

# レプリケーション

# 単発読み取りとトランザクション
## トランザクション外の単発読み取り
単発の読み取りのことを指し、下記2種類が存在する。

1. 強力な読み取り
2. ステイル読み取り

### 強力な読み取り
読み取り時のタイムスタンプまでにcommitされた内容を確実に返却する。
リージョン構成ならコチラだけで十分らしい。（Googleは語る）

### ステイル読み取り
stalenessは「ちょっと古い」という意味らしい。
その名の通り、読み取り時のタイムスタンプまでにcommitされた内容を確約せず、ちょっと古い断面のデータを返却する。
レイテンシーが低く、読み取りにそこまでコストを掛けられない場合に利用する。
ただし、リージョン構成の場合は、マルチリージョン構成のような読み取りと書き込みの差は大きく発生しないのでレイテンシ減少の恩恵は少ない。
ステイル読み取りにも2種類ある

1. バウンドステイルネス
2. 正確なステイルネス

公式ドキュメントでもちょっとよくわからない説明がしてある。
正確性はバウンドステイルネスのほうが高く、レイテンシが低いのは正確なステイルネスであるらしい。
どちらも設定したステイルネス値だけの幅で最新の読み取り情報を取り出すので、少し古いものが出てくる。

### 読み取りの場合のソース例
#### クエリで読み取りを行う場合

ただしこれが強力な読み取りなのか記載はない。

```go
func query(ctx context.Context, w io.Writer, client *spanner.Client) error {
        stmt := spanner.Statement{SQL: `SELECT SingerId, AlbumId, AlbumTitle FROM Albums`}
        iter := client.Single().Query(ctx, stmt)
        defer iter.Stop()
        for {
                row, err := iter.Next()
                if err == iterator.Done {
                        return nil
                }
                if err != nil {
                        return err
                }
                var singerID, albumID int64
                var albumTitle string
                if err := row.Columns(&singerID, &albumID, &albumTitle); err != nil {
                        return err
                }
                fmt.Fprintf(w, "%d %d %s\n", singerID, albumID, albumTitle)
        }
}
```
#### 強力な読み取り

これは明確に強力な読み取りという記載があったとり方。

```go
func read(ctx context.Context, w io.Writer, client *spanner.Client) error {
        iter := client.Single().Read(ctx, "Albums", spanner.AllKeys(),
                []string{"SingerId", "AlbumId", "AlbumTitle"})
        defer iter.Stop()
        for {
                row, err := iter.Next()
                if err == iterator.Done {
                        return nil
                }
                if err != nil {
                        return err
                }
                var singerID, albumID int64
                var albumTitle string
                if err := row.Columns(&singerID, &albumID, &albumTitle); err != nil {
                        return err
                }
                fmt.Fprintf(w, "%d %d %s\n", singerID, albumID, albumTitle)
        }
}
```

#### 正確なステイルネス
```go
func readStaleData(ctx context.Context, w io.Writer, client *spanner.Client) error {
        ro := client.ReadOnlyTransaction().WithTimestampBound(spanner.ExactStaleness(15 * time.Second))
        defer ro.Close()

        iter := ro.Read(ctx, "Albums", spanner.AllKeys(), []string{"SingerId", "AlbumId", "AlbumTitle"})
        defer iter.Stop()
        for {
                row, err := iter.Next()
                if err == iterator.Done {
                        return nil
                }
                if err != nil {
                        return err
                }
                var singerID int64
                var albumID int64
                var albumTitle string
                if err := row.Columns(&singerID, &albumID, &albumTitle); err != nil {
                        return err
                }
                fmt.Fprintf(w, "%d %d %s\n", singerID, albumID, albumTitle)
        }
}
```

#### バウンドステイルネス
```go
func readStaleData(ctx context.Context, w io.Writer, client *spanner.Client) error {
        ro := client.ReadOnlyTransaction().WithTimestampBound(spanner.MaxStaleness(15 * time.Second))
        defer ro.Close()

        iter := ro.Read(ctx, "Albums", spanner.AllKeys(), []string{"SingerId", "AlbumId", "AlbumTitle"})
        defer iter.Stop()
        for {
                row, err := iter.Next()
                if err == iterator.Done {
                        return nil
                }
                if err != nil {
                        return err
                }
                var singerID int64
                var albumID int64
                var albumTitle string
                if err := row.Columns(&singerID, &albumID, &albumTitle); err != nil {
                        return err
                }
                fmt.Fprintf(w, "%d %d %s\n", singerID, albumID, albumTitle)
        }
}
```

#### インデックスを利用した読み取り方法
これも強力な読み取りなのかどうか記載なし。たぶん強力？？
```go
func readUsingIndex(ctx context.Context, w io.Writer, client *spanner.Client) error {
        iter := client.Single().ReadUsingIndex(ctx, "Albums", "AlbumsByAlbumTitle", spanner.AllKeys(),
                []string{"AlbumId", "AlbumTitle"})
        defer iter.Stop()
        for {
                row, err := iter.Next()
                if err == iterator.Done {
                        return nil
                }
                if err != nil {
                        return err
                }
                var albumID int64
                var albumTitle string
                if err := row.Columns(&albumID, &albumTitle); err != nil {
                        return err
                }
                fmt.Fprintf(w, "%d %s\n", albumID, albumTitle)
        }
}
```

## トランザクション
トランザクションはデータベース内の列、行、およびテーブルにまたがる時間内の単一論理ポイントにおいてアトミックに実行される読み取りと書き込みのセットのことと定義されている。

### 読み取り書き込み

### 読み取り専用

### (来週)

# DDLとSQL設計（来週）