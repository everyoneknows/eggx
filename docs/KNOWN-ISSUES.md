# eggx v0.2.0 Known Issues

v0.2.0は、既知のリリースブロッカーがないことを確認した公開版です。以下の軽微な問題と制約は残っています。

## Web UIのバージョン表示

Web UIには次のように表示されます。

```text
eggx v0.1.2
```

これは内部ゲノムの管理番号です。GitHub Releaseの `v0.2.0` とは別の番号であり、古い配布物を誤って入れたことを意味しません。

## 補助メタデータの空欄

`hatch-result.json`の一部に空欄または `unknown` が残ることがあります。

例:

```text
eggx_version
fertilization_prompt_sha256
hatch_iso_revision
```

孵化完了、Web、worker、SQLite、Git clean、再起動検証には影響しません。

## 初回孵化に時間がかかる

初回はPython仮想環境、依存パッケージ、Codex CLIなどを準備します。ネットワーク状況によって数分以上かかります。

`pip install --upgrade pip`やrequirements導入中は、しばらく画面変化が少ないことがあります。

## `[exited]`表示

`eggx-hatch-attach`の接続先が正常終了したあと、次だけが表示されることがあります。

```text
[exited]
```

次を確認してください。

```bash
sudo test -f /var/lib/eggx/hatch/complete
systemctl is-active eggx.service
systemctl is-active eggx-worker.service
systemctl is-active nginx.service
```

## 日本語UIのみ

v0.2.0のWeb UI、孵化画面、主要メッセージは日本語のみです。

英語対応は次版以降で予定しています。

## ISO版未提供

v0.2.0は、既存のクリーンなDebianへtar.gzから導入する方式のみです。

ISO版は次版以降の候補です。

## 対応環境の範囲

最終確認はDebian 13.6 amd64の仮想マシンで行いました。

Debian 13.5以降を想定していますが、次は未検証または保証外です。

- Debian以外のLinux distribution
- arm64
- Secure Boot
- Wi-Fiだけの環境
- すべての物理PC
- VirtualBox、VMware、Hyper-Vの全構成
- 公開Cloud環境

## Web認証なし

これは不具合ではなく、v0.2.0の設計上の制約です。

家庭内LAN限定で使用し、インターネットへ公開しないでください。
