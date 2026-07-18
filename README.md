# eggx

> **The product is the capacity to grow.**

eggx（エッグス）は、普段の言葉で教えると、実装、テスト、配備、記録まで行いながら育つ「アプリの卵」です。

v0.2.0は、eggxをクリーンなDebianへ導入できる初の実用公開版です。ただし、現在も実験段階のソフトウェアです。完成済みの万能アプリを配るのではなく、自分の環境で少しずつ育てるための基盤を配ります。

現在のWeb UIは日本語のみです。英語対応は次版以降で予定しています。

## 重要な警告

eggxのWeb UIにはログイン認証がありません。

- 家庭内LANなど、信頼できるネットワーク内だけで使用してください
- ルーターのポート転送やリバースプロキシでインターネットへ公開しないでください
- 1環境を1人で使う前提です
- 初期ログイン `installer / install` は、最初のログイン直後に `passwd` で変更してください
- eggxへ秘密情報、認証情報、個人情報を入力しないでください

詳しくは [セキュリティ上の前提](docs/SECURITY.md) を確認してください。

## v0.2.0でできること

- Web画面から育成依頼を受け付ける
- 今すぐ育てる依頼と、夜間にまとめて育てる依頼を分ける
- Codex CLIを使って実装を行う
- テスト後にGitへ記録する
- health check付きで配備する
- 失敗時に中核状態を保護し、診断記録を残す
- 再起動後もWeb、worker、履歴を維持する

初期状態には、利用者向けの完成アプリはほとんどありません。何を育てるかは利用者が教えます。

## 対応環境

### 最終確認済み

- Debian 13.6
- amd64 / x86-64
- クリーンな仮想マシン
- 有線LANとDHCP
- sudoを使える既存ユーザー

### 想定対応

- Debian 13.5以降
- CPU 2コア以上
- メモリ 2GB以上
- ストレージ 16GB以上
- インターネット接続

上記は目安です。すべてのハードウェアや仮想化環境での動作を保証するものではありません。

## インストール

GitHub Releasesから次の2ファイルをダウンロードします。

```text
eggx_v02.sh.tar.gz
eggx_v02.sh.tar.gz.sha256
```

Debian上でSHA-256を確認し、展開して実行します。

```bash
sha256sum -c eggx_v02.sh.tar.gz.sha256

mkdir -p ~/eggx-install
tar -xzf eggx_v02.sh.tar.gz -C ~/eggx-install
cd ~/eggx-install/eggx_v02

sudo bash ./eggx_v02.sh
sudo /usr/local/sbin/eggx-hatch-attach
```

初回孵化には数分かかることがあります。処理が完了して接続画面が閉じた場合、`[exited]`と表示されることがあります。

完了後、ブラウザから次を開きます。

```text
http://DebianのIPアドレス/
```

詳しい手順は [INSTALL.md](docs/INSTALL.md) を確認してください。

## 正式配布物

eggx v0.2.0の正式tar.gz:

```text
eggx_v02.sh.tar.gz
```

SHA-256:

```text
0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b
```

## 検証結果

v0.2.0の公開候補は、クリーンなDebian 13.6 VMで次を確認しています。

- 141 tests passed
- self-care contract v8.0: 8/8 passed
- 初回孵化完了
- complete marker作成
- 再起動後にfirstbootが再走しない
- post-reboot checks passed
- `eggx.service`、`eggx-worker.service`、`nginx.service`が復帰
- Web health status `ok`

詳しい記録は [VERIFICATION-v0.2.0.md](docs/VERIFICATION-v0.2.0.md) にあります。

## 既知の制約

- Web UIには内部ゲノムのバージョンとして `eggx v0.1.2` と表示されます
- 一部の補助メタデータには空欄または `unknown` が残ります
- 現在のUIは日本語のみです
- ISO版はv0.2.0に含まれません
- 初回孵化はネットワーク状況により時間がかかります

詳しくは [KNOWN-ISSUES.md](docs/KNOWN-ISSUES.md) を確認してください。

## バージョンについて

- `v0.1-concept` は、eggxの概念と初期実験を残した歴史的なタグです
- `v0.2.0` は、Debianへ実際に導入できる初の配布版です
- Web UIの `v0.1.2` は内部ゲノムの管理番号です

既存の [CONCEPT.md](CONCEPT.md) は、v0.1の思想と出発点を残す文書として維持します。

## 文書

- [Release Notes](RELEASE-NOTES.md)
- [インストール](docs/INSTALL.md)
- [セキュリティ](docs/SECURITY.md)
- [既知の問題](docs/KNOWN-ISSUES.md)
- [トラブルシューティング](docs/TROUBLESHOOTING.md)
- [v0.2.0検証記録](docs/VERIFICATION-v0.2.0.md)

## ライセンス

MIT License

Copyright (c) 2026 Karin
