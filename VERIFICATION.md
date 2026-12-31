# TLS 実装の仕様照合と相互運用テスト

検証日 2027-01-01 JST。対象はこの変更に含まれる Emela の TLS 1.3 クライアントと PostgreSQL 通信経路です。実装担当による仕様照合と動作確認を記録します。独立した第三者の監査や、安全性の認証は受けていません。

## 検証結果

macOS arm64、Emela 0.30.0 (3d7eee3)、Wasmtime 52.0.0、wasm-tools 1.264.0、OpenSSL 3.6.5、PostgreSQL 17.12 で確認しました。OpenSSL は証明書生成と照合に使い、直接接続する Native・Wasm の TLS は Emela で実装しています。

- PgClient の 50 件を JS・Native・Wasm で、Native アダプタの 2 件を JS・Native で実行し、延べ 154 件が成功しました。
- 生の TCP から PostgreSQL の SSLRequest を送り、TLS 1.3、SCRAM-SHA-256、SQL、トランザクションを実行しました。Wasm と Native の直接接続で、サーバーの pg_stat_ssl が TLSv1.3 と TLS_CHACHA20_POLY1305_SHA256 を返すこと、60,000 バイトのパラメータが一致することを確認しました。
- テスト用の RSA ルート CA、ECDSA P-256 中間 CA、ECDSA P-256 サーバー証明書を発行し、OpenSSL でもチェーンとホスト名を確認しました。サーバーは末端証明書と中間証明書を送信し、クライアントにはルートのみを事前配布しました。
- WASI のネットワーク許可なし、DNS 名の不一致、ローカルに信頼するルートがない場合はそれぞれ接続を拒否しました。Wasm に公開したディレクトリは CA ファイル専用です。
- 既存の JS 接続、Native の証明書固定、平文ループバック、JS ホスト経由のテストも通過しました。5 つの Pome で emela-ai の check が成功し、Emela Owl のブロック対象は 0 件でした。依存の既存警告 W2301、W4003、W4004 は残っています。

## 照合した仕様と確認点

| 対象 | 実装で確認した条件 | 検証 |
| --- | --- | --- |
| [PostgreSQL SSL](https://www.postgresql.org/docs/17/protocol-flow.html#PROTOCOL-FLOW-SSL) | [TLS の開始](src/tls.emel)で S 応答を要求し、拒否時はログインを中止 | SSL 拒否、誤った応答、EOF |
| [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4) | [ハンドシェイク](src/tls_handshake.emel)で提示したグループ、スイート、証明書に合う署名方式を確認し、CertificateVerify と Finished の検証後にアプリケーション鍵を使用 | RSA-PSS と ECDSA の実通信、未提示の選択肢と重複拡張の拒否 |
| [鍵導出](https://www.rfc-editor.org/rfc/rfc8446.html#section-7.1) | [SHA-256 の鍵スケジュール](src/key_schedule.emel)で TLS ラベル、トランスクリプトのハッシュ、送受信の鍵を分離 | [RFC 8448](https://www.rfc-editor.org/rfc/rfc8448.html#section-3) のハンドシェイク秘密とクライアント側の鍵導出例 |
| [レコード](https://www.rfc-editor.org/rfc/rfc8446.html#section-5) | [通番と IV](src/tls_record.emel)から nonce を作り、ヘッダーを認証。通番上限や認証失敗で処理を停止 | [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439.html#section-2.8.2) の暗号化例、異なる通番、変更したタグ・ヘッダー、複数レコードの読み出し |
| [X25519](https://www.rfc-editor.org/rfc/rfc7748.html#section-6.1) と [P-256](https://www.rfc-editor.org/rfc/rfc5903.html#section-8.1) | [X25519](src/montgomery.emel) の全ゼロ共有値を拒否。[P-256](src/secp.emel) は非圧縮、座標の範囲、曲線上の点を確認 | RFC の公開鍵・共有値、スカラー境界、無効な点 |
| [ECDSA](https://www.rfc-editor.org/rfc/rfc3279.html#section-2.2.3) | [署名検証](src/secp.emel)で DER の正整数と範囲を確認 | [RFC 6979 A.2.5](https://www.rfc-editor.org/rfc/rfc6979.html#appendix-A.2.5)、OpenSSL で作成した 10 組の署名と変更後のメッセージを 3 ターゲットで照合 |
| [RSA](https://www.rfc-editor.org/rfc/rfc8017.html#section-8) | [PKCS#1 v1.5 と PSS](src/pss.emel) を区別。PSS は SHA-256、MGF1-SHA256、salt 32 バイト | OpenSSL の署名、証明書の [PSS パラメータ](https://www.rfc-editor.org/rfc/rfc4055.html#section-3.1)、salt 長の不一致 |
| [証明書パス](https://www.rfc-editor.org/rfc/rfc5280.html#section-6) と [サーバー名](https://www.rfc-editor.org/rfc/rfc9525.html#section-6) | [DER](src/der.emel) の署名対象を保存。[各発行者の検証](src/chain.emel)で有効期間、発行者名、署名、CA 制約、深さ、鍵用途、拡張鍵用途、DNS SAN とローカルの信頼先を検査 | 中間証明書の欠落、期限、署名不一致、CA 制約、用途不一致、未対応の critical 拡張、末尾のルート有無 |
| [信頼ストア](src/trust.emel) | SSL_CERT_FILE の明示指定が無効なら停止。WASI では事前公開したディレクトリ内のファイルを指定 | macOS の CA ファイル 128 件、Alpine Linux の CA ファイル 118 件の読み込み、設定の優先順位 |

## 対応範囲と残る制約

- 順序付き証明書列は最大 8 枚、1 枚 65,535 バイトまで。信頼する PEM バンドルは 4 MiB、2,048 枚までです。発行者名は DER 一致、DNS は大文字小文字を区別しない ASCII 完全一致に限定します。CN、ワイルドカード、IP SAN、証明書の並べ替え、AIA 取得、CRL・OCSP の失効確認には対応しません。名前制約など対応しない制約があるパスは拒否します。
- Unix の CA ファイルを読みます。Apple Keychain のユーザー別の信頼設定、Windows の証明書ストアは参照しません。TLS は RSA 公開指数 65537 の 2048・3072・4096 ビット鍵と P-256 を対象とし、SHA-256 以外の証明書署名は対象外です。
- TLS 1.3 の単一暗号スイートでサーバー認証を行います。クライアント証明書、鍵更新、再開、HelloRetryRequest は未対応です。実行環境での定時間動作、メモリ上の秘密データの消去は保証していません。
- 再実行手順は [CI](.github/workflows/ci.yml) と [README](README.md) にあります。個別の OpenSSL 照合と OS の証明書数はローカル検証時の値です。CI は毎回新しい証明書と一時 DB を作成します。
