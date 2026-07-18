# トラブルシューティング

## SHA-256が一致しない

インストールを中止してください。

正式SHA-256:

```text
0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b
```

Debian:

```bash
sha256sum -c eggx_v02.sh.tar.gz.sha256
```

Windows PowerShell:

```powershell
Get-FileHash .\eggx_v02.sh.tar.gz -Algorithm SHA256
Get-Content .\eggx_v02.sh.tar.gz.sha256
```

不一致の場合は、Releaseから2ファイルを再取得してください。過去のRC候補や別SHAのtar.gzを使用しないでください。

## 展開後にeggx_v02.shが見つからない

```bash
find ~/eggx-install -maxdepth 3 -type f -name 'eggx_v02.sh' -print
```

正式アーカイブでは、通常次にあります。

```text
~/eggx-install/eggx_v02/eggx_v02.sh
```

## 孵化画面へ戻りたい

```bash
sudo /usr/local/sbin/eggx-hatch-attach
```

SSHを切断してもtmux内で処理が継続している場合があります。

## `[exited]`とだけ表示された

正常終了後にも表示されます。状態を確認してください。

```bash
sudo test -f /var/lib/eggx/hatch/complete &&
echo 'PASS: complete marker present'

systemctl is-active eggx.service
systemctl is-active eggx-worker.service
systemctl is-active nginx.service
```

## 孵化ログを確認したい

```bash
sudo tail -n 200 /var/lib/eggx/hatch/firstboot.log
```

systemd journal:

```bash
sudo journalctl -u eggx-firstboot.service --no-pager -n 200
```

## Webが開かない

Debian内部で確認します。

```bash
curl -i http://127.0.0.1/healthz
curl -i http://127.0.0.1/
```

サービス状態:

```bash
systemctl status eggx.service --no-pager
systemctl status eggx-worker.service --no-pager
systemctl status nginx.service --no-pager
```

nginx設定:

```bash
sudo nginx -t
```

IPアドレス:

```bash
hostname -I
```

家庭内LANの端末から `http://IPアドレス/` を開きます。HTTPSではありません。

## workerが動かない

```bash
systemctl status eggx-worker.service --no-pager
sudo journalctl -u eggx-worker.service --no-pager -n 200
```

Codex認証が完了しているか、Web画面の案内も確認してください。

## 再起動後の確認

```bash
systemctl is-enabled eggx-firstboot.service
systemctl is-active eggx-firstboot.service

sudo test -f /var/lib/eggx/hatch/post-reboot-passed &&
echo 'PASS: post reboot check passed'

sudo cat /var/lib/eggx/hatch/post-reboot-result.json
sudo cat /var/lib/eggx/hatch/post-reboot-certification.json
```

正常時、firstbootは `disabled` かつ `inactive` です。post-reboot serviceはoneshotのため、成功後に `inactive (dead)` となることがあります。`status=0/SUCCESS`と結果ファイルを確認してください。

## データベース確認

```bash
sudo -u eggx-parent sqlite3 /var/lib/eggx/eggx.sqlite3 'PRAGMA quick_check;'
```

期待値:

```text
ok
```

## 初期パスワード警告が出る

初期値を変更します。

```bash
passwd
```

初期ログイン:

```text
installer / install
```

## GitHub Issueへ貼る前に

ログから次を削除してください。

- パスワード
- token
- device code
- 認証URL
- Cookie
- SSH秘密情報
- 家庭内LANの不要な個人情報
