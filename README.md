# PgClient

Emela 0.30.0 から PostgreSQL のプロトコル 3.0 を使うための Pome です。SCRAM-SHA-256 認証、パラメータ付きの検索・更新、トランザクションに対応します。ドライバ、通信アダプタ、TLS ホストはすべて Emela で書いています。

| 利用側 | DB への接続 | 入口 |
| --- | --- | --- |
| JS（Node.js） | 証明書とホスト名を検証する TLS で直接接続 | `PgClient.connect` |
| Native | `x/tcp` で直接接続し、Emela の TLS 1.3 でサーバー証明書を照合（実験版） | `PgNative.connect` |
| Native | `x/tcp` で 127.0.0.1 に平文で接続（明示した場合のみ） | `PgNative.local` と `PgClient.session` |
| Wasm（WASI）・Native | Emela の JS ホストが TLS ソケットを開く | `Bridge.guest` と `PgClient.session` |

[Emela 0.30.0 の標準ライブラリ](https://github.com/emela-lang/emela/blob/v0.30.0/crates/emela-core/lib/std/tcp.emel) では、Native と Wasm の `Std.Tcp` の接続操作をビルドすると E5001 になります。Native は `x/tcp` にソケットを任せ、[TLS の処理](src/tls.emel) を Emela で行います。Wasm 単体での TCP 接続には未対応です。Native 用の依存を別の Pome に分けてあるため、共通部分は全ターゲットで使えます。

## 試す

このディレクトリから実行します。実 DB のテストには Docker、OpenSSL 3、Node.js、C コンパイラ、Wasmtime が必要です。

```sh
export PATH="$HOME/.emela/bin:$PATH"
emela --version
emela pome install
emela test --target js
emela test --target native
emela test --target wasm
emela test --target native native
./integration/check
```

[検証スクリプト](integration/check) は PostgreSQL 17 のコンテナと証明書を作り、テスト終了時に片付けます。既存のデータベースには接続しません。テストでは [同じ SQL](integration/src/lib.emel) を上の各経路で実行し、サーバーの `pg_stat_ssl` で暗号化の有無を確認します。自己署名証明書を信頼する前に JS の接続が失敗することも検査します。Native では [TLS 1.3 と暗号方式をサーバーで確認](integration/native/src/tls.emel) し、複数の TLS レコードに分かれる 60,000 バイトのパラメータを往復します。

## 別の Pome から使う

利用側がこのリポジトリの隣にある場合、以下を利用側の `Pome.toml` に追加し、`emela pome install` を実行します。依存名はローカル開発用の識別子です。

```toml
[dependencies]
"github.com/Nyanziba/emela-pg-client" = "v0.1.0"

[replace]
"github.com/Nyanziba/emela-pg-client" = { path = "../emela-pg-client" }
```

JS からの接続例です。環境変数 `PGHOST`、`PGUSER`、`PGDATABASE`、`PGPASSWORD` を設定し、`emela run --target js` で実行します。ポートは 5432 です。独自 CA を使う例は [実 DB テストの起動処理](integration/src/main.emel) にあります。

```emela
import Std.Process.{Process}
import Std.Env.{Env}
import Std.Console.{Console}
import Std.Tcp.{SystemRoots}
import PgClient.{Login}

error Missing(name: String)

fn required(name: String) -> String fails Missing uses { Env } {
  env <- Env
  env.get(name).or_fail(Missing(name:))
}

fn main() {
  with Process() {
    console <- Console
    login = Login(
      user: required("PGUSER"),
      database: required("PGDATABASE"),
      password: required("PGPASSWORD"),
    )
    result = PgClient.connect(required("PGHOST"), 5432, SystemRoots, login, || {
      PgClient.transaction(|| PgClient.query("SELECT $1::text AS title", [Some("猫")]))
    })
    console.print_line("#{result.rows}")
  }
}
```

- `query` は列名、列順の行データ、完了タグを返します。パラメータは `$1` から順に渡します。値は UTF-8 テキストで、`None` は SQL の NULL、`Some("")` は空文字です。型を推論できない箇所では `$1::int` のように明示します。
- `execute` は完了タグの末尾の件数を `Int` で返します。件数のない DDL なら 0 です。1 回に 1 文を受け付け、結果全体をメモリに保持します。受信する本文の上限は 1 メッセージあたり 16 MiB です。COPY、プール、ストリーミングには未対応です。
- `transaction` は正常終了でコミット、失敗でロールバックします。途中の SQL エラーを捕捉してもサーバーが失敗状態なら取り消します。入れ子と、コールバック内での手動のトランザクション制御は避けてください。同じ接続は一度に 1 操作に使います。
- `PgError.code` にサーバー由来の SQLSTATE が入ります。通信の途絶や壊れた応答で同期を失った接続は使い回せません。タイムアウトを設ける場合は接続スコープ全体を `Task.timeout` で囲んでください。
- 認証は SCRAM-SHA-256 のみで、反復回数は 4,096〜65,536 回です。パスワードは UTF-8 のまま使います。SASLprep が必要な場合は呼び出し側で正規化してください。

## Native と Wasm

Native の直接接続は [PgNative](native/src/lib.emel) を使います。[利用側の依存指定](integration/native/Pome.toml) のうち、`/integration` はテスト専用です。`x/tcp` のホスト関数を使うため、利用側にも `[external]` の許可が必要です。[起動例](integration/native/src/main.emel) の `PgNative.connect` に DNS 名、ポート、信頼するサーバー証明書の PEM 本文、ログイン情報、SQL を実行する関数を渡します。TLS が拒否されると接続を終了します。平文でのローカル接続は `PgNative.local` で明示します。

**Native の TLS は実験版です。** 信頼できる別経路で事前に入手したサーバー証明書を 1 枚指定してください。提示された証明書の DER 全体、DNS 名と SAN の完全一致（ASCII の大文字小文字は区別しません）、有効期間、サーバーの署名と Finished を検証します。証明書の更新時は登録した PEM の差し替えが必要です。CA チェーン検証、ワイルドカード、IP アドレスの SAN、クライアント証明書、再開、KeyUpdate は扱いません。第三者監査は未実施で、各実行環境での定時間動作や秘密データの消去は保証できません。

対応する組み合わせは TLS 1.3、ChaCha20-Poly1305/SHA-256、X25519 または P-256、RSA-PSS/SHA-256 です。証明書の RSA 公開鍵は 2048・3072・4096 ビット、公開指数 65537 に対応します。

[Wasm 内で TLS を行う結合テスト](integration/src/wasm_tls.emel) もあります。[ループバック専用ホスト](host/src/loopback.emel) が TCP を開き、ゲストが SSLRequest、TLS、SCRAM と SQL を処理します。この追加テストは別途ビルドし、専用ディレクトリに信頼する `server.crt` を置いて両者を起動します。ホストには `PGPORT`、ゲストには `PGPASSWORD` を渡します。ホストとディレクトリを管理する環境も信頼できることが前提です。

Wasm の直接接続には、コンパイラが WASI ソケットを取り込み、接続・読み書き・終了をホスト関数に対応付ける必要があります。0.30.0 の [Wasm バックエンド](https://github.com/emela-lang/emela/blob/v0.30.0/crates/emela-codegen-wasm/src/emit/runtime/wasi/tcp.rs) が扱うのはレジストリの作成と解放だけで、[利用側から追加した Wasm 外部関数](https://github.com/emela-lang/emela/blob/v0.30.0/crates/emela-codegen-wasm/src/check/external.rs) も受け付けません。調査時点の selfhost では、WASI ソケットに加えて、このクライアントが使う `effect`、`handler`、`suspend fn` のサポートも必要です。

TLS ホストを使う場合は、[ゲスト](integration/src/guest.emel) が SQL、パラメータ処理、SCRAM 認証、サーバー署名検証を担当します。[ホスト](host/src/main.emel) は `PGHOST`、`PGPORT`、必要なら `PGSSLROOTCERT` の絶対パスを受け取り、通信だけを担当します。パスワードを環境変数で渡すのはゲストだけです。

**この方式は検証用です。** ホストとの受け渡しには、SQL と結果を含むバイト列を Base64 で一時ファイルに書きます。Base64 には暗号化の効果はありません。セッションごとに専用の非公開ディレクトリ（0700）を作り、WASI にそのディレクトリだけを公開し、終了時に削除します。[起動と後片付け](integration/check) の `hosted` を参照してください。応答待ちは約 60 秒、ホストのセッション全体は 120 秒が上限です。

## Emela Owl と emela-ai

隣に `emela-owl` と `emela-ai` がある構成です。Owl は Emela 0.30.0 正式版を組み込んだビルドを使います。[API カード](cards.json) から日本語で検索したり、DB なしで正常例と異常例を実行したりできます。

```sh
for p in . native host integration integration/native; do
  ../emela-owl/target/release/emela-owl --official --deny-review --audit-suppressions "$p"
  ../emela-ai/api check "$p" --json
done
../emela-ai/api --pome . トランザクション --hint
../emela-ai/api --pome . PgClient.connect --brief
../emela-ai/api --pome native PgNative.local --brief
hash_dir="$HOME/.emela/pomes/github.com/emela-lang/x/hash@v0.1.0"
../emela-ai/api --pome . --pome "$hash_dir" PgClient.Wire.row --run
../emela-ai/api --pome . --pome "$hash_dir" PgClient.Wire.server_error --run
```

公式の `emela lint` は、`x/hash` 0.1.0 の対応版の宣言（W2301）と、Native 用の `x/tcp` 0.1.1 のハンドラに関する警告（W4003、W4004）で終了コード 1 になります。これらの警告は抑制していません。
