# eggx v0.2.0 Release Notes

> **The product is the capacity to grow.**

公開日: 2026年7月18日  
作者: Karin  
ライセンス: MIT

## 概要

eggx v0.2.0は、普段の言葉で教えると、実装、テスト、配備、記録まで行いながら育つ「アプリの卵」の初の実用公開版です。

完成済みの万能アプリを配るのではなく、利用者が自分の環境で育てるための基盤を配布します。実用可能な公開版として検証していますが、ソフトウェア自体は現在も実験段階です。

現在のWeb UIは日本語のみです。英語対応は次版以降で予定しています。

## 今回の公開範囲

v0.2.0で公開するのは、Debian直接インストール版です。

```text
eggx_v02.sh.tar.gz
eggx_v02.sh.tar.gz.sha256
```

ISO版は含みません。ISOによる導入は次版以降の候補です。

`v0.1-concept`は概念と初期実験を保存したタグとして残します。v0.2.0は、その概念をクリーンなDebianへ導入できる形にした最初の配布版です。

## 主な機能

- Web画面から育成依頼を受け付ける
- 今すぐ実行する依頼と夜間待機を分ける
- Codex CLIによる実装
- 自動テスト
- Gitへの記録
- health check付き配備
- workerによる一件ずつの処理
- 失敗時の診断記録と中核状態の保護
- 再起動後のWeb、worker、履歴の復帰

初期状態には、利用者向けの完成アプリはほとんどありません。

## 対応環境

最終確認済み:

```text
Debian 13.6
amd64 / x86-64
クリーンな仮想マシン
有線LAN / DHCP
sudo可能な既存ユーザー
```

想定対応:

```text
Debian 13.5以降
CPU 2コア以上
メモリ 2GB以上
ストレージ 16GB以上
インターネット接続
```

これらは動作目安です。すべての物理機、仮想化製品、ネットワーク構成を保証するものではありません。

## 最小インストール手順

GitHub Releaseから2ファイルをダウンロードしたDebian上で実行します。

```bash
sha256sum -c eggx_v02.sh.tar.gz.sha256

mkdir -p ~/eggx-install
tar -xzf eggx_v02.sh.tar.gz -C ~/eggx-install
cd ~/eggx-install/eggx_v02

sudo bash ./eggx_v02.sh
sudo /usr/local/sbin/eggx-hatch-attach
```

詳しい手順は [docs/INSTALL.md](docs/INSTALL.md) を参照してください。

## 重要なセキュリティ上の前提

eggxのWeb UIにはログイン認証がありません。

- 家庭内LANなど、信頼できるネットワーク内だけで使用してください
- インターネットへ直接公開しないでください
- 1環境1ユーザーを前提とします
- 初期ログインは `installer / install` です
- 最初のログイン直後に `passwd` で変更してください
- 秘密情報や認証情報を育成依頼へ含めないでください

## 公開前検証

クリーンなDebian 13.6 VMで、正式公開候補そのものを使用して確認しました。

```text
pytest                         141 passed
self-care contract            v8.0 passed
contract checks               8/8 passed
hatch completed               true
complete marker               present
post-reboot result            passed
eggx.service                  active
eggx-worker.service           active
nginx.service                 active
Web health                    ok
Web UI                        eggx v0.1.2
```

契約試験8項目:

```text
home_page
native_form
immediate_enqueue
night_enqueue
duplicate_guard
worker_claim
node_communication_absent
peer_routes_404
```

検証時に配備された内部ゲノムcommit:

```text
57bca54f995cdf688bcd10c36f366cfd6396dd76
```

これは検証対象となった内部ゲノムのcommitです。GitHubのv0.2.0タグが指すリポジトリcommitとは別の管理対象です。

## 正式SHA-256

```text
0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b
```

Linux:

```bash
sha256sum -c eggx_v02.sh.tar.gz.sha256
```

Windows PowerShell:

```powershell
Get-FileHash .\eggx_v02.sh.tar.gz -Algorithm SHA256
Get-Content .\eggx_v02.sh.tar.gz.sha256
```

## Known Issues

### Web UIのバージョン表示

Web UIには内部ゲノムの管理番号として `eggx v0.1.2` と表示されます。GitHub上の配布版 `v0.2.0` との不一致ではありません。

### 補助メタデータ

孵化結果の補助情報に、空欄または `unknown` が残る項目があります。孵化、Web、worker、データベース、再起動検証には影響しません。

### 初回孵化に時間がかかる

初回はPython環境、依存パッケージ、Codex CLIの準備を行うため、ネットワーク状況によって数分以上かかることがあります。

### 日本語UIのみ

v0.2.0のWeb UIと孵化画面は日本語のみです。英語対応は次版以降で予定しています。

### ISO版なし

v0.2.0は既存のクリーンなDebianへ導入する方式だけを提供します。

## v0.2.0に含まれないもの

- ISOイメージ
- インターネット公開用の認証機能
- 複数ユーザー管理
- 他のeggx個体との通信
- 外部サービスへの無制限な操作権限
- すべての環境での動作保証

## ライセンス

MIT License  
Copyright (c) 2026 Karin
