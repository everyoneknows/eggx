# eggx v0.2.0 GitHub公開チェックリスト

## 1. 文書反映前

- [ ] `03eggx`が `Karin-Laboratory/eggx` のGitリポジトリである
- [ ] `v0.1-concept`タグがremoteに存在する
- [ ] working treeの現在状態を確認した
- [ ] 未commitの重要な変更がない

```powershell
Set-Location 'C:/Users/USER\OneDrive\Desktop\Karinlab\03eggx'
git status --short
git remote -v
git tag --list
```

## 2. 文書を反映

ZIP展開先で:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\apply-v020-docs.ps1
```

この処理は既存ファイルをリポジトリの隣へバックアップします。

`CONCEPT.md`と`.gitignore`は変更しません。

## 3. 差分確認

```powershell
Set-Location 'C:/Users/USER\OneDrive\Desktop\Karinlab\03eggx'

git status --short
git diff --check
git diff -- README.md CITATION.cff
git diff --stat
```

確認事項:

- [ ] 作者名が `Karin`
- [ ] MIT License
- [ ] 正式SHAが `0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b`
- [ ] `v0.1-concept`を削除していない
- [ ] `CONCEPT.md`を維持している
- [ ] 秘密情報がない
- [ ] 家庭内IPや認証codeを不要に掲載していない
- [ ] 棄却済みSHAがない
- [ ] tar.gz本体をmainへcommitしていない

SHA確認:

```powershell
Get-ChildItem -Recurse -File |
  Select-String -SimpleMatch '0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b'
```

README、Release Notes、検証記録など、正式SHAを記載する文書だけが見つかることを確認します。過去候補のSHAは公開文書へ転記しません。

## 4. commit

```powershell
git add README.md RELEASE-NOTES.md LICENSE CITATION.cff `
  GITHUB-RELEASE-BODY.md PUBLICATION-CHECKLIST.md docs

git commit -m "Release eggx v0.2.0"
```

## 5. mainをpush

```powershell
git push origin main
```

GitHub上でmainの表示を確認します。

## 6. tagを作成

現在のHEADが公開したいcommitであることを確認します。

```powershell
git status --short
git log --oneline --decorate -3
git rev-parse HEAD
```

問題なければ:

```powershell
git tag -a v0.2.0 -m "eggx v0.2.0"
git push origin v0.2.0
```

注意:

- 検証時の内部ゲノムcommit `57bca54f995cdf688bcd10c36f366cfd6396dd76` は、GitHubリポジトリのtag commitと同一である必要はありません
- tag作成後に文書や配布物を差し替えないでください
- 修正が必要ならv0.2.1へ送ります

## 7. GitHub Releaseを作成

GitHubで `v0.2.0` タグからReleaseを作成します。

Release title:

```text
eggx v0.2.0 自動で育つアプリの卵
```

本文:

```text
GITHUB-RELEASE-BODY.md
```

添付:

```text
eggx_v02.sh.tar.gz
eggx_v02.sh.tar.gz.sha256
```

添付前にWindowsで再確認:

```powershell
Set-Location 'C:/Users/USER\OneDrive\Desktop\Karinlab\01egg\RC2'

$Actual = (Get-FileHash .\eggx_v02.sh.tar.gz -Algorithm SHA256).Hash.ToLower()
$Expected = ((Get-Content .\eggx_v02.sh.tar.gz.sha256 -Raw) -split '\s+')[0].ToLower()

$Actual
$Expected
$Actual -eq $Expected
```

期待値:

```text
0850b5fa1f46df41c9277bcd9eb0bf260638a4a71da330bac3cdaa60bba9670b
True
```

## 8. 公開後

- [ ] Release Assetsの2ファイルをダウンロードできる
- [ ] Release画面のSHAが正式値と一致する
- [ ] READMEのリンクが切れていない
- [ ] Zenodoがv0.2.0を保存した
- [ ] DOIが発行された
- [ ] `CITATION.cff`へDOIを追加するか判断した
- [ ] READMEへDOI badgeを追加した
- [ ] DOI追記だけを別commitにした
- [ ] Qiita記事からGitHub Releaseへリンクした

## 9. 公開後の修正方針

v0.2.0のtar.gzは凍結済みです。

軽微な問題:

```text
Known Issuesへ追記
v0.2.1で修正
```

公開を取り消す級の問題:

```text
Releaseへ警告
必要ならassetを非公開化
原因を固定
新しいSHAで再試験
```
