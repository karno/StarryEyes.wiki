# Krileのメンテナンス

## 設定のバックアップ
設定ファイルは %userprofile%\appdata\local\krile に存在します。

このディレクトリを全てバックアップすればOKです。

## キーアサインの初期化
Krileの起動時に %userprofile%\appdata\local\krile\default.txt が存在しない場合、作成されます。

## 設定の消去/アンインストール
%userprofile%\appdata\local\krile 以下を消去することで行えます。  
または、Krileの起動時に起動オプション`-maintenance`を付加すると、設定の消去やデータベースの初期化などを対話的に実行することができます。  
ex) `krile.exe -maintenance`

## 強制アップデート
バージョン情報ダイアログから、「最新バージョンを使用しています。」のメッセージをダブルクリックすることで行えます。  
または、起動オプション `-maintenance` を付加することで開かれるメンテナンスダイアログからクリーンインストール(すべての設定とデータベースを消去してアップデート)を行うことも出来ます。  
ex) `krile.exe -maintenance`
