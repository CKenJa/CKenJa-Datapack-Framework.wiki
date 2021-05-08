アンインストールを司るモジュール。

これまではこのフレームワークが複数入った状態の場合を想定してアンインストール関数を用意できなかったが、このモジュールの導入でできるようになったんじゃないかな(知らん)

* 変更履歴
ver4 追加

* 使い方
前提: dataモジュール
- ckj00:uninstall/loadを#ckj00:data/loadに登録する
- フレームワークの各モジュールのアンインストール関数をckj00:data/uninstallに登録する
- アプリケーションのload関数でckj00:uninstall/installを呼び出す
- アプリケーションのuninstall関数でckj00:uninstall/.mcfunctionを呼び出す