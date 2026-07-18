# eggx v0.2.0 公開候補検証記録

検証日: 2026年7月18日  
検証個体: VM410  
判定: 公開可

## 配布物

```text
eggx_v02.sh.tar.gz
eggx_v02.sh.tar.gz.sha256
```

正式SHA-256:

```text
0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b
```

tar.gz実体とsidecarの一致をWindows PowerShellで確認しました。

## 検証環境

```text
OS       Debian 13.6
Arch     x86_64 / amd64
Kernel   6.12.95+deb13-amd64
方式     クリーンDebianへの直接インストール
Hostname eggx-410
```

## インストール

通常利用者と同じ経路で確認しました。

1. tar.gzを既存Debianユーザーのホームへ転送
2. 手動展開
3. `sudo bash ./eggx_v02.sh`
4. `sudo /usr/local/sbin/eggx-hatch-attach`
5. 初回孵化完了
6. 再起動
7. post-reboot検証

公開ラッパーでは次を確認しています。

```text
kit manifest 70/70
payload直下のkitを厳密に1個へ制限
kit/debian/install-debian.shを明示実行
.git混入拒否
/var/tmpへstage
STAGE_ROOT 0755
staged kitをeggx-parentが読み取り可能
利用者ホームの権限を変更しない
終了時に一時領域を削除
```

## 初回孵化結果

```text
pytest                  141 passed
certification JSON      passed
self-care contract      v8.0 passed
stage.phase             completed
stage.completed         true
complete marker         present
healthz                 ok
SQLite quick_check      ok
Git clean               true
ownership               eggx-parent:eggx-parent
```

内部ゲノムcommit:

```text
57bca54f995cdf688bcd10c36f366cfd6396dd76
```

## self-care contract v8.0

8項目すべてpassed:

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

## 初回起動時のサービス

```text
eggx.service            active
eggx-worker.service     active
nginx.service           active
eggx-firstboot.service  active (exited), status=0/SUCCESS
```

`eggx-firstboot.service`はoneshotとして成功終了後、自分自身をdisableしました。

## 再起動検証

再起動前boot ID:

```text
77b26ab9-c0e1-4f37-86e4-61e64d4c89e1
```

再起動後boot ID:

```text
630257d3-5677-493e-bda5-b7e90a9efb1b
```

判定:

```text
boot ID changed                   passed
complete marker preserved         passed
firstboot disabled                passed
firstboot inactive                passed
firstboot rerun journal           no entries
post-reboot service exit          status=0/SUCCESS
post-reboot-passed marker         present
```

post-reboot contract v8.0:

```text
eggx.service                      passed
eggx-worker.service               passed
nginx.service                     passed
health                            passed
new_boot_id                       passed
404:/api/peers                    passed
404:/api/peer/v1/health           passed
```

再起動後サービス:

```text
eggx.service                      active
eggx-worker.service               active
nginx.service                     active
```

Web health:

```json
{
  "commit": "57bca54f995cdf688bcd10c36f366cfd6396dd76",
  "errors": [],
  "status": "ok",
  "version": "v0.1.2"
}
```

## バージョン表示

GitHub Releaseは `v0.2.0` です。

Web UIの `v0.1.2` は内部ゲノムの管理番号で、配布版の取り違えではありません。

## 最終判定

クリーンなDebianへの導入、初回孵化、契約試験、再起動後の永続性、Web、worker、nginx、SHA-256一致を確認しました。

既知のリリースブロッカーはありません。
