# XSOverlay の Chromium 子プロセスが起動直後に落ちる

XSOverlay で左手首のオーバーレイや VRCX の通知が出なくなったときの原因と対処のメモ。別ドライブの Steam ライブラリにインストールしていると起きる。

## 症状

- XSOverlay（Steam 版、S ドライブのライブラリにインストール）で、左手首のオーバーレイと VRCX の通知が出ない
- ログでは全画面の UI が `UI TERMINAL FAILURE` になる
- Chromium 側のログでは、GPU プロセスが `exit_code=-1073741515` で終了することを繰り返している。これは `0xC0000135`（`STATUS_DLL_NOT_FOUND`）のこと
- XSOverlay のバージョン変更（680 と 702 で確認）、キャッシュ削除、PC の再起動では直らなかった

## 原因

XSOverlay の UI は CEF（Chromium Embedded Framework）で動いている。Chromium の子プロセスは、サンドボックスのために権限を絞った状態で起動する。この権限では、インストールフォルダに `ALL APPLICATION PACKAGES` の読み取り権限がないと `libcef.dll` を開けず、ACCESS DENIED になる。

子プロセスは代わりの検索先（System32 や PATH）も探すが、そこに `libcef.dll` はない。結局 `STATUS_DLL_NOT_FOUND` で落ちる。

Process Monitor で、子プロセスが `libcef.dll` を開こうとして ACCESS DENIED になる様子を確認した。公式 CEF（111.2.6）のサンプルアプリでも、非管理者ユーザーで同じ権限条件にすると同じ落ち方を再現できた。権限をつけると正常に起動した。

C ドライブの Program Files 配下には、この権限が標準で付いているので起きない。「別ドライブの Steam ライブラリ」と「サンドボックスを有効にした CEF アプリ」が重なったときに起きる。

## 対処

管理者権限のコマンドプロンプトで、インストールフォルダ全体に読み取り権限をつける。

```text
icacls "S:\Game\Steam\steamapps\common\XSOverlay_Beta" /grant *S-1-15-2-1:(OI)(CI)RX /T
```

`*S-1-15-2-1` は `ALL APPLICATION PACKAGES` の SID。フォルダのパスは自分の環境に合わせる。

## 更新後に再発した場合

Steam の更新やブランチの切り替えでファイルが入れ替わると、権限が元に戻ることがある。Steam は新しいファイルを一時フォルダ（`steamapps\downloading`）に落としてから移動するので、移動後のファイルには、フォルダに付けた権限が引き継がれない。

このときは GPU プロセスだけが `0xC0000022`（`STATUS_ACCESS_DENIED`）で落ちる。

恒久対処として、`steamapps` フォルダ全体（`downloading`、`common`、`temp` を含む）に、継承ありで同じ権限を付けた。以降にダウンロードされるファイルは、最初から権限を持つ。

```text
icacls "S:\Game\Steam\steamapps" /grant *S-1-15-2-1:(OI)(CI)RX /T
```

## 補足

- 問題に気づいたのは VR を久しぶりに使ったときで、いつから起きていたかはわからない
- Windows Update やドライバは関係なかった
