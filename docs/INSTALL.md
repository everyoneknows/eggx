# eggx v0.2.0 インストール

## 対象

この手順は、クリーンなDebian 13.5以降のamd64環境へeggx v0.2.0を導入するためのものです。

最終確認はDebian 13.6の仮想マシンで行っています。

## 必要なもの

- Debian 13.5以降
- amd64 / x86-64
- sudoを使える既存ユーザー
- 有線LANまたは安定したネットワーク
- DHCPでIPアドレスを取得できる環境
- インターネット接続
- CPU 2コア以上の目安
- メモリ 2GB以上の目安
- 空きストレージ 16GB以上の目安

## 1. Releaseファイルを取得

GitHub Releaseから次の2ファイルを同じフォルダへ保存します。

```text
eggx_v02.sh.tar.gz
eggx_v02.sh.tar.gz.sha256
```

正式SHA-256:

```text
0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b
```

## 2. SHA-256を確認

Debian:

```bash
sha256sum -c eggx_v02.sh.tar.gz.sha256
```

次が表示されることを確認します。

```text
eggx_v02.sh.tar.gz: OK
```

Windows PowerShellで確認する場合:

```powershell
$File = '.\eggx_v02.sh.tar.gz'
$Sidecar = '.\eggx_v02.sh.tar.gz.sha256'

$Actual = (Get-FileHash $File -Algorithm SHA256).Hash.ToLower()
$Expected = ((Get-Content $Sidecar -Raw) -split '\s+')[0].Trim().ToLower()

"実ファイル : $Actual"
"sidecar    : $Expected"
$Actual -eq $Expected
```

`True`にならない場合はインストールしないでください。

## 3. 展開

```bash
mkdir -p ~/eggx-install
tar -xzf ~/eggx_v02.sh.tar.gz -C ~/eggx-install
cd ~/eggx-install/eggx_v02
```

ダウンロード場所がホーム以外の場合は、tar.gzのパスを変更してください。

## 4. インストーラを実行

```bash
sudo bash ./eggx_v02.sh
```

インストーラは、必要なDebianパッケージ、eggx専用ユーザー、systemd unit、nginx設定、初回孵化処理を準備します。

主な配置先:

```text
eggx本体       /opt/eggx
永続データ     /var/lib/eggx
孵化設計原本   /usr/share/eggx-hatch
```

## 5. 孵化画面へ接続

```bash
sudo /usr/local/sbin/eggx-hatch-attach
```

初回孵化では、Python環境、依存パッケージ、Codex CLI、Web、workerなどを準備します。ネットワーク状況によって時間がかかります。

画面を閉じても、孵化処理はtmux内で継続します。再接続する場合も同じコマンドを使います。

処理完了後に画面が閉じ、次の表示だけが残ることがあります。

```text
[exited]
```

これは失敗表示とは限りません。下記の確認を行ってください。

## 6. 初期パスワードを変更

初期ログイン:

```text
ユーザー名: installer
パスワード: install
```

最初のログイン直後に必ず変更します。

```bash
passwd
```

eggxのWeb UIには認証がないため、外部へ公開しないでください。

## 7. 完了確認

```bash
sudo test -f /var/lib/eggx/hatch/complete &&
echo 'PASS: complete marker present'

systemctl is-active eggx.service
systemctl is-active eggx-worker.service
systemctl is-active nginx.service

curl -fsS http://127.0.0.1/healthz
```

期待される状態:

```text
complete marker present
eggx.service active
eggx-worker.service active
nginx.service active
health status ok
```

## 8. Web UIを開く

DebianのIPアドレスを確認します。

```bash
hostname -I
```

家庭内LANの別端末から開きます。

```text
http://DebianのIPアドレス/
```

## 9. 再起動確認

```bash
sudo reboot
```

再接続後:

```bash
systemctl is-enabled eggx-firstboot.service
systemctl is-active eggx-firstboot.service

sudo test -f /var/lib/eggx/hatch/post-reboot-passed &&
echo 'PASS: post reboot check passed'

systemctl is-active eggx.service
systemctl is-active eggx-worker.service
systemctl is-active nginx.service
```

正常な例:

```text
eggx-firstboot.service disabled
eggx-firstboot.service inactive
post reboot check passed
主要3サービス active
```

## Codex CLIについて

eggxの成長機能にはCodex CLIの認証が必要です。利用可能条件、認証方法、サービス仕様はCodex CLI側の現行仕様に依存します。

認証情報やtokenをGitHub、Issue、ログ共有へ含めないでください。
