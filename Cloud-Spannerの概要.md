# 概要
以下の3つの用語を覚えてよむべし
#### TrueTime
すべてのサーバで共有される分散クロック。
すべてのサーバのすべてのタイムスタンプの前後関係を保証する。

Spannerではトランザクションの前後保証の要のタイムスタンプとして利用される。

#### 外部整合性
外部整合性のある環境では、Cloud Spanner が実際にはパフォーマンスや可用性の向上のために複数のサーバー（場合によっては複数のデータセンター）でトランザクションを実行している場合でも、すべてのトランザクションが順次実行されるかのようにシステムが動作します。
さらに、1つのトランザクションが完了してから別のトランザクションのcommitが開始する場合、クライアントは、最初のトランザクションの効果が反映されないまま2 番目のトランザクションの効果が反映されるという状態に遭遇することはありません。
直感的には、Cloud Spannerは単一マシンのデータベースと区別されません。
これもTrueTimeあって前後の直列化を可能としているからなんです。

#### MVCC（マルチバージョン同時実行制御）
書き込みのブロックをしないで読み取りをさせる目的で、不変なデータバージョンを複数保持していること（Postgreｓとかでもやっている気がする）
単一のサーバであれば、タイムスタンプ保証があるが、複数サーバで保証されないと、MVCCのタイムスタンプは狂ってどれが新しいのか古いのかわからなくなる。
でもTrueTimeがあるから分散してるけどMVCCできるんです。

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
## データモデル
- データベースは1つ以上のテーブルを持つことができる（テーブルは最大で2,０４８個まで）
- テーブルは行、列、値を構造にもち、主キーを備える
- 値は型指定してある。型にはスカラー型or配列型がある
- 1つ以上のセカンダリインデックスをテーブルに定義できる（主キーがプライマリインデックス）

## テーブル間の親子関係
Spannerではテーブルの結合（親しいデータの結合）を考えると物理的に近いことが望ましいが、主キーを適切に設定して何もしないと、物理的に分散してしまう。

それを防止するために物理的に同じ場所にデータを配置するためにテーブル構造に親子関係を作ることができる。

ただし、作れる親子関係は最大7層。

#### Google先生の例
`Customer`テーブルと`Invoices`テーブルがある状態で、特定のお客様に対する請求書が頻繁に取得される場合は、
`Customer`を親、`Invoices`を子として定義することで、`Invoices`の1行以上と`Customer`の1行を物理的に同一のノードに格納するようにする。
これによって論理的に独立した2つのテーブルに対してデータ局所的な関係性を宣言することができる。

## 主キーとインタリーブ
主キーはテーブルに1つ以上存在し、親テーブルがN個の主キーを持つならば、子テーブルもN個の主キーを持ち同じ列順序である必要がある。

同じ列順序にしてあることで、同じノードの親データの後ろに子データが複数挿入される構造になる。
上記の親と子で同一の主キー列を保持してデータを挿入することをインタリーブと呼ぶ。
インタリーブされた行は最上位のテーブルの行の一部とみなされる。
そのため行サイズ制限4GBよりも小さくする必要がある。

![インタリーブされたテーブル](https://cloud.google.com/spanner/docs/images/singers_albums_interleaved_physical.svg?hl=ja)

ただし、インタリーブしすぎるとホットスポットを生み出すことになるので、階層を深くしすぎず、あえて分けることも大切。
```
-- Schema hierarchy:
-- + Singers
--   + Albums (interleaved table, child table of Singers)
--     + Songs (interleaved table, child table of Albums)
```
から
```
-- Schema hierarchy:
-- + Singers (top-level table)
--   + Albums (interleaved table, child table of Singers)
-- + Songs (top-level table)
```
のようにSongsを兄弟テーブルにすることでホットスポットを避けることができる。

主キーは連番などを指定すると、Spannerの特性で同じノードに格納されていってしまう。
これをすると、範囲検索の際に特定ノードに対してアクセスが集中してホットスポットになる。
これを防ぐためにアプリケーション側で主キーを設定する場合は、下記を利用する。
- キーをハッシュ化する。
- UUIDを利用する。
- 主キー列の順番を入れ替える。
これによってノードにデータが分散して負荷分散が可能となる。

## データベースのスプリット
サーバのリソース限界（2TB)に近づくと、Spannerはデータをスプリットという塊に分断して物理的に別のサーバに格納する。
スプリットの境界は親テーブルで定義され、特定サーバへのアクセスが多いと、スプリットを新しく追加して負荷分散させることを自動で行う。

### スキーマの例(Google先生は語る)
#### ただのテーブル１つ
![Singers](https://cloud.google.com/spanner/docs/images/singers_logical.svg?hl=ja)

```sql
CREATE TABLE Singers (
  SingerId   INT64 NOT NULL,
  FirstName  STRING(1024),
  LastName   STRING(1024),
  SingerInfo BYTES(MAX),
) PRIMARY KEY (SingerId);
```
![](https://cloud.google.com/spanner/docs/images/singers_physical.svg?hl=ja)
#### 兄弟テーブル2つ
![Albums](https://cloud.google.com/spanner/docs/images/albums_logical.svg?hl=ja)

```
-- Schema hierarchy:
-- + Singers (sibling table of Albums)
-- + Albums (sibling table of Singers)
```

```sql
CREATE TABLE Singers (
  SingerId   INT64 NOT NULL,
  FirstName  STRING(1024),
  LastName   STRING(1024),
  SingerInfo BYTES(MAX),
) PRIMARY KEY (SingerId);

CREATE TABLE Albums (
  SingerId     INT64 NOT NULL,
  AlbumId      INT64 NOT NULL,
  AlbumTitle   STRING(MAX),
) PRIMARY KEY (SingerId, AlbumId);
```

![](https://cloud.google.com/spanner/docs/images/singers_albums_noninterleaved_physical.svg?hl=ja)

#### 親子テーブル2つ

```
-- Schema hierarchy:
-- + Singers
--   + Albums (interleaved table, child table of Singers)
```

```sql
CREATE TABLE Singers (
  SingerId   INT64 NOT NULL,
  FirstName  STRING(1024),
  LastName   STRING(1024),
  SingerInfo BYTES(MAX),
) PRIMARY KEY (SingerId);

CREATE TABLE Albums (
  SingerId     INT64 NOT NULL,
  AlbumId      INT64 NOT NULL,
  AlbumTitle   STRING(MAX),
) PRIMARY KEY (SingerId, AlbumId),
  INTERLEAVE IN PARENT Singers ON DELETE CASCADE;
```

![](https://cloud.google.com/spanner/docs/images/singers_albums_interleaved_physical.svg?hl=ja)

#### 2階層親子テーブル3つ
![Songs](https://cloud.google.com/spanner/docs/images/songs_logical.svg?hl=ja)

```
-- Schema hierarchy:
-- + Singers
--   + Albums (interleaved table, child table of Singers)
--     + Songs (interleaved table, child table of Albums)
```

```sql
CREATE TABLE Singers (
  SingerId   INT64 NOT NULL,
  FirstName  STRING(1024),
  LastName   STRING(1024),
  SingerInfo BYTES(MAX),
) PRIMARY KEY (SingerId);

CREATE TABLE Albums (
  SingerId     INT64 NOT NULL,
  AlbumId      INT64 NOT NULL,
  AlbumTitle   STRING(MAX),
) PRIMARY KEY (SingerId, AlbumId),
  INTERLEAVE IN PARENT Singers ON DELETE CASCADE;

CREATE TABLE Songs (
  SingerId     INT64 NOT NULL,
  AlbumId      INT64 NOT NULL,
  TrackId      INT64 NOT NULL,
  SongName     STRING(MAX),
) PRIMARY KEY (SingerId, AlbumId, TrackId),
  INTERLEAVE IN PARENT Albums ON DELETE CASCADE;
```

![](https://cloud.google.com/spanner/docs/images/singers_albums_songs_interleaved_physical.svg?hl=ja)

## インデックス
インデックスの作成において考慮がいるポイントは下記3点
- インデックスの貼り方（範囲）
- STORING句
- Nullインデックス
- Uniqueインデックス

#### インデックスの貼り方(範囲)
インデックスはインタリーブを加味して貼ることができる。
通常はデータベース全体に貼る場合は、
```sql
CREATE INDEX SingersByFirstLastName ON Singers(FirstName, LastName)
CREATE INDEX SongsBySongName ON Songs(SongName)
```
とするが、特定の塊に対してインデックスを貼る場合は、
```sql
CREATE INDEX SongsBySingerSongName ON Songs(SingerId, SongName),
    INTERLEAVE IN Singers

CREATE INDEX SongsBySingerAlbumSongName ON Songs(SingerId, AlbumId, SongName),
    INTERLEAVE IN Albums
```
とできるらしい。

#### STORING句
インデックスに列のコピーをもたせるらしい
```sql
CREATE INDEX AlbumsByAlbumTitle2 ON Albums(AlbumTitle) STORING (MarketingBudget)
```
更新もカスケードされると信じている。

#### Nullインデックス
SpannerはNullに対しても最低値としてインデックスを貼るらしい。
Nullを含まないインデックスの作り方は、
```sql
CREATE NULL_FILTERED INDEX SingersByFirstLastNameNoNulls ON Singers(FirstName, LastName)
```
というように`NULL_FILTERED`をつけてあげるらしい。
ただしこうすると、Nullを結果に含むクエリにはインデックスが働かなくなる。

例えば、
```sql
FROM Singers@{FORCE_INDEX=SingersByFirstLastNameNoNulls}
WHERE FirstName = "John"
```
`LastName`に`Null`が入る可能性があり、入っているとインデックスがはたらない。

この場合は、事前に`Null`をフィルタリングしてあげる必要があるため以下のSQLになる。
```
SELECT FirstName, LastName
FROM Singers@{FORCE_INDEX=SingersByFirstLastNameNoNulls}
WHERE FirstName = "John" AND LastName IS NOT NULL
```

#### Uniqueインデックス
インデックスのキーをUniqueにすることができる。
データ挿入時もインデックス側のキー制約に引っかかるとデータが作成されないらしい。（不便では）

いつ使うの変わらない機能...

# レプリケーション
SpanenerはPaxosベースの同期レプリケーションを行っている。
書き込みと読み込み時に実施していることは下記、
- 書き込みをcommitする前に、投票権のあるレプリカによる採決を行う。これによってほぼ同時にレプリカ同士が書き込みを行えるらしい
- 読み取りは個別にCommitがされているものとして基本的には最新のデータを返却できるらしい

スプリットの保存と複製もPaxosが行う。
Paxosレプリカセット内で下記の種類のレプリカが存在し役割を持つ。

|レプリカの種類| 投票権があるか |リーダになれるか |読み込み処理受付できる|書き込み処理受付できる|
|---|---|---|---|---|
|リーダ(読み書きの中のリーダ)  |○|-|○|○|
|読み書き  |○|○|○|x|
|読み取り専用|x|x|○|x|
|ウイットネス|○|x|x|x|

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
以下の3パターンの時をこのトランザクションに分類する
- 1つ以上の読み取り結果に依存して1つの書き込みを行う
- 1つのアトミックな塊として1つ以上の書き込みを行う
- 1つ以上の読み取りに応じて1つ以上の書き込みを行う。またはその可能性がある場合

読み書きの中で読み取りロックと書き込みロックを単一のTrueTimeスタンプを利用することで処理同士の直列化を実現する。
これで処理の独立性も保つことができて、全体としては単一の時間に処理が完結したように見せる事ができる。

以後のトランザクションの流れの例でも、度々読み取りロックと書き込みロックを取得して、前後関係を作り上げる。
そのため、msの世界ではトランザクションがアボートされる可能性を多分に持つ。そのためトランザクションが成功するまで一定のリトライ制御をする必要がある。

外部整合性と直列化可能性を利用して下記のようなことを実現している。
![並行トランザクションの実行例](https://cloud.google.com/spanner/docs/images/serializability_example.svg?hl=ja)
上記で`c1<c2`を保証することがTrueTimeで一つの時間軸で比較できるので問題ないらしい。
更に、仮に`Txn2`で`A`への書き込みが、`c1`より早く発生しても、書き込みロックを取得しているので問題ない（きがする）。

#### 実装サンプル
```sql
CREATE TABLE Albums (
  SingerId        INT64 NOT NULL,
  AlbumId         INT64 NOT NULL,
  AlbumTitle      STRING(MAX),
  MarketingBudget INT64
) PRIMARY KEY (SingerId, AlbumId);
```
上記テーブルを想定する。
`Alubums(1,1)`へ`Albums(2,2)`のBudgetから$200,000を移す場合の例が以下

```go
func writeWithTransaction(ctx context.Context, w io.Writer, client *spanner.Client) error {
        _, err := client.ReadWriteTransaction(ctx, func(ctx context.Context, txn *spanner.ReadWriteTransaction) error {
                getBudget := func(key spanner.Key) (int64, error) {
                        row, err := txn.ReadRow(ctx, "Albums", key, []string{"MarketingBudget"})
                        if err != nil {
                                return 0, err
                        }
                        var budget int64
                        if err := row.Column(0, &budget); err != nil {
                                return 0, err
                        }
                        return budget, nil
                }
                album2Budget, err := getBudget(spanner.Key{2, 2})
                if err != nil {
                        return err
                }
                if album2Budget >= 300000 {
                        album1Budget, err := getBudget(spanner.Key{1, 1})
                        if err != nil {
                                return err
                        }
                        const transfer = 200000
                        album1Budget += transfer
                        album2Budget -= transfer
                        cols := []string{"SingerId", "AlbumId", "MarketingBudget"}
                        txn.BufferWrite([]*spanner.Mutation{
                                spanner.Update("Albums", cols, []interface{}{1, 1, album1Budget}),
                                spanner.Update("Albums", cols, []interface{}{2, 2, album2Budget}),
                        })
                }
                return nil
        })
        return err
}
```

### 読み取り専用
読み取り専用トランザクションは単一読み取りではない複数の読み取りを同一TrueTimeスタンプで取得したい場合に利用する。
トランザクションとして、TrueTimeに基づいた整合性の合うデータを読み取れるし、この場合はロックを利用しない。
```go
func readOnlyTransaction(ctx context.Context, w io.Writer, client *spanner.Client) error {
        ro := client.ReadOnlyTransaction()
        defer ro.Close()
        stmt := spanner.Statement{SQL: `SELECT SingerId, AlbumId, AlbumTitle FROM Albums`}
        iter := ro.Query(ctx, stmt)
        defer iter.Stop()
        for {
                row, err := iter.Next()
                if err == iterator.Done {
                        break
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

        iter = ro.Read(ctx, "Albums", spanner.AllKeys(), []string{"SingerId", "AlbumId", "AlbumTitle"})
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

### パーティション化DMLトランザクション(次回)

### ロック
Spannerでは下記2種類のロックを使っている
- 読み取りのときの共有的なロック
- 書き込みのときの排他的なロック

遷移的には、読み取り共有ロックで様々なトランザクションが資源`A`に対して読み取りを行う。その一つが`A`へ書き込みをしようとすると、新しい読み取り共有ロックを防ぎ、既存の読み取り共有ロックがすべて解除されたときに、書き込み排他ロックへアップグレードする。

デッドロックの検出は「負傷待機型」アルゴリズム、または、wound-wait デッドロック防止アルゴリズムを使っているらしい。
基本的には先に発行されたトランザクションを優先して、新しいトランザクションでデッドロックが発生しないようにしている。（もしくは新しいトランザクションをアボートさせてうまく発生しないようにしているみたいに見える。）

## 読み取りとトランザクションの流れの例
Google先生の[資料](https://cloud.google.com/spanner/docs/whitepapers/life-of-reads-and-writes?hl=ja#aside-distributed-filesystems)と、それをもとに絵にした[資料](https://docs.google.com/presentation/d/1vYkAYSBeN6rFQ81V9cv0D9yXioSfKrzqyxr3f_3bo-o/edit#slide=id.g5a0898481e_0_257)を参照

# DMLとSQL設計（次回）