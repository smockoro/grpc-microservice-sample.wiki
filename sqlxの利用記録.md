<!-- vim: set fileencoding=utf-8 : -->
# sqlx利用記録
本項では、[sqlx](https://github.com/jmoiron/sqlx)の利用記録を記載する。

参照したページは下記
- [公式リポジトリソースコード](https://github.com/jmoiron/sqlx)
- [公式GoDoc](https://godoc.org/github.com/jmoiron/sqlx)
- [公式ユーザページ](http://jmoiron.github.io/sqlx)

## 今回利用したこと
`sql/database`を既存で利用して作成してきた部分を置き換える目的で利用

### 現状把握
例えば、以下が`userRepository`を導入して、`Insert`を行う部分である。

```go
type userRepository struct {
	db *sql.DB
}

func NewUserRepository(db *sql.DB) repo.UserRepository {
	return &userRepository{db: db}
}

func (u *userRepository) connect(ctx context.Context) (*sql.Conn, error) {
	c, err := u.db.Conn(ctx)
	if err != nil {
		return nil, status.Error(codes.Unknown, "User Database Connect Error"+err.Error())
	}
	return c, nil
}

func (u *userRepository) Insert(ctx context.Context, user *api.User) (int64, error) {
	c, err := u.connect(ctx)
	if err != nil {
		return -1, err
	}
	defer c.Close()

	res, err := c.ExecContext(ctx,
		"INSERT INTO users(`name`, `age`, `mail`, `address`) VALUES(?, ?, ?, ?)",
		user.Name, user.Age, user.Mail, user.Address)
	if err != nil {
		return -1, status.Error(codes.Unknown, "failed to insert user"+err.Error())
	}

	id, err := res.LastInsertId()
	if err != nil {
		return -1, status.Error(codes.Unknown, "failed to retrieve user id"+err.Error())
	}

	return id, nil
}
```

上記では、`NewUserRepository`に`sql/database`の`*sql.DB`を渡して、`userRepository`構造体を返却し、
`userRepository`で`Insert`などを行えるようにしている。

`sqlx`は`sql/database`のInterfaceを実装しているので、
`NewUserRepository`時に渡す`*sql.DB`を`*sqlx.DB`に変更しても利用できる。

しかし、それでは`sqlx`特有の構造体へのマッピングが利用できないなど利用する意味がなくなる。
まずは、`sqlx`を利用することでメリットとなる部分を洗い出す。

#### `Insert`メソッドでの利用検討
`Insert`メソッドでの利用を考える。

```go
func (u *userRepository) Insert(ctx context.Context, user *api.User) (int64, error) {
	c, err := u.connect(ctx)
	if err != nil {
		return -1, err
	}
	defer c.Close()

	res, err := c.ExecContext(ctx,
		"INSERT INTO users(`name`, `age`, `mail`, `address`) VALUES(?, ?, ?, ?)",
		user.Name, user.Age, user.Mail, user.Address)
	if err != nil {
		return -1, status.Error(codes.Unknown, "failed to insert user"+err.Error())
	}

	id, err := res.LastInsertId()
	if err != nil {
		return -1, status.Error(codes.Unknown, "failed to retrieve user id"+err.Error())
	}

	return id, nil
}
```

`Insert`では、`u.connect(ctx)`を利用して`*sql.Conn`を取得して、`c.ExecContext`を利用して、
データの挿入を実施している。
`sqlx`を利用して冗長な箇所がなくせるとすれば、`NamedExecContext`を利用して`ExecContext`で、
すべての要素をプレースホルダーに入れている部分である。

ただし、`NamedExecContext`を利用する場合は、`*sql.Conn`ではなく、`*sqlx.DB`を利用する必要がある。

実際の対応としては、変更元が

```go
res, err := c.ExecContext(ctx,
	"INSERT INTO users(`name`, `age`, `mail`, `address`) VALUES(?, ?, ?, ?)",
	user.Name, user.Age, user.Mail, user.Address)
```

であり、変更後は、

```go
res, err := u.db.NamedExecContext(ctx,
	"INSERT INTO users(`name`, `age`, `mail`, `address`) VALUES(:name, :age, :mail, :address)",
	user)
```

となる。
記載のポイントとしては、`user`構造体のフィールド要素をおそらく、リフレクションで取得して、`:name`へ埋め込んでいる。
別名で埋め込む場合は、構造体のフィールドへタグ付けすることで対応ができるらしい。

#### `SelectByID`と`SelectAll`メソッドでの利用検討
`*sql.Conn`を`u.connect`を利用して取得して、下記queryを利用してデータを取得する。

```go
// SelectByID
res, err := c.QueryContext(ctx,
	"SELECT `id`, `name`, `age`, `mail`, `address` FROM users WHERE `id` = ?",
	id)

// SelectAll
rows, err := c.QueryContext(ctx, "SELECT `id`, `name`, `age`, `mail`, `address` FROM users")
```

ここでは、`sqlx`の`QueryxContext`を利用した変更を行う。
理由としては、`QueryxContext`を利用して返却された、`sqlx.Rows`にある`StructScan`メソッドを利用したいからである。

変更後の各クエリ呼び出しは下記となる。

```go
// SelectByID
res, err := u.db.QueryxContext(ctx,
	"SELECT `id`, `name`, `age`, `mail`, `address` FROM users WHERE `id` = ?",
	id)
// SelectAll
rows, err := u.db.QueryxContext(ctx, "SELECT `id`, `name`, `age`, `mail`, `address` FROM users")
```

実際にメインの変更である。`StructScan`部分の変更については下記となる。

まず、`SelectByID`は、

```go
// 変更前
var user api.User
if err := res.Scan(&user.Id, &user.Name, &user.Age, &user.Mail, &user.Address); err != nil {
	return nil, status.Error(codes.Unknown, err.Error())
}

// 変更後
var user api.User
if err := res.StructScan(&user); err != nil {
	return nil, status.Error(codes.Unknown, err.Error())
}
```

となる。`StructScan`のおかげで、全要素を適宜マッピングさせる必要がなくなっている。

次に、`SelectAll`は、

```go
// 変更前
list := []*api.User{}
for rows.Next() {
	user := new(api.User)
	if err := rows.Scan(&user.Id, &user.Name, &user.Age, &user.Mail, &user.Address); err != nil {
		return nil, status.Error(codes.Unknown, err.Error())
	}
	list = append(list, user)
}

// 変更後
list := []*api.User{}
for rows.Next() {
	var user api.User
	if err := rows.StructScan(&user); err != nil {
		return nil, status.Error(codes.Unknown, err.Error())
	}
	list = append(list, &user)
}
```

となる。こちらも適宜要素ごとに割り付けていた部分が簡略化されている。

※`new`からしれっと`var`で定義するやり方に変更したのは記法を揃えたいからだけ。

#### `Update`メソッドでの利用検討
こちらは、渡された`*api.User`を用いてクエリを発行することがメインなので、`Insert`のときと同様に`NamedExecContext`を利用することが良い。

実際の変更は下記である。

```go
// 変更前
res, err := c.ExecContext(ctx,
	"UPDATE users SET `name`=?, `age`=?, `mail`=?, `address`=? WHERE `id`=?",
	user.Name, user.Age, user.Mail, user.Address, user.Id)

// 変更後
res, err := u.db.NamedExecContext(ctx,
	"UPDATE users SET `name`=:name, `age`=:age, `mail`=:mail, `address`=:address WHERE `id`=:id",
	user)
```

#### `Delete`メソッドでの利用検討
`Delete`では`NamedExecContext`を利用するほどプレースホルダーに要素が存在しないため、標準の`ExecContext`を利用する方式とした。

```go
res, err := u.db.ExecContext(ctx, "DELETE FROM users WHERE `id`=:id", id)
```

### [実際の変更内容](https://github.com/smockoro/grpc-microservice-sample/commit/07126b27594ec9ca259a9fd9f04d088a828c421b)

- `userRepository`の`connect`メソッド排除
- `NewUserRepository`での`*sqlx.DB`の受け取り
が細かい変更としてその他存在する。