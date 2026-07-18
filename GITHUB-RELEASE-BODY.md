# eggx v0.2.0 自動で育つアプリの卵

> **The product is the capacity to grow.**

eggx v0.2.0は、普段の言葉で教えると、実装、テスト、配備、記録まで行いながら育つ「アプリの卵」の初の実用公開版です。

現在も実験段階のソフトウェアです。Web UIは日本語のみで、英語対応は次版以降で予定しています。

## ダウンロード

Release Assetsから次の2ファイルをダウンロードしてください。

```text
eggx_v02.sh.tar.gz
eggx_v02.sh.tar.gz.sha256
```

SHA-256:

```text
0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b
```

## 対応環境

確認済み:

```text
Debian 13.6 / amd64
クリーンな仮想マシン
```

想定:

```text
Debian 13.5以降
CPU 2コア以上
メモリ 2GB以上
ストレージ 16GB以上
インターネット接続
sudo可能な既存ユーザー
```

## インストール

```bash
sha256sum -c eggx_v02.sh.tar.gz.sha256

mkdir -p ~/eggx-install
tar -xzf eggx_v02.sh.tar.gz -C ~/eggx-install
cd ~/eggx-install/eggx_v02

sudo bash ./eggx_v02.sh
sudo /usr/local/sbin/eggx-hatch-attach
```

## 重要

eggxのWeb UIにはログイン認証がありません。

- 家庭内LANなど、信頼できるネットワーク内だけで使用してください
- インターネットへ公開しないでください
- 初期ログインは `installer / install` です
- 最初のログイン直後に `passwd` で変更してください
- 1環境1ユーザーを前提とします

## 検証結果

```text
141 tests passed
self-care contract v8.0: 8/8 passed
initial hatch: passed
post-reboot checks: passed
eggx / worker / nginx: active
Web health: ok
```

## Known Issues

- Web UIには内部ゲノム番号 `eggx v0.1.2` と表示されます
- 一部の補助メタデータに空欄または `unknown` があります
- 初回孵化には数分以上かかる場合があります
- 現在のUIは日本語のみです
- ISO版は含まれません

詳しくはリポジトリの `RELEASE-NOTES.md`、`docs/INSTALL.md`、`docs/KNOWN-ISSUES.md`を確認してください。
