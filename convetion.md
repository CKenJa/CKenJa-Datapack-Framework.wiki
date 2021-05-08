# 禁止事項
* フレームワークの関数の上書き
* フレームワークの変更が許可されていないスコアボードやストレージの変更

# 必須事項
* [Lantern load](https://github.com/LanternMC/Load)をつかってload関数を呼び出す
* uninstall関数を作り、関数ckj00:uninstall/を呼び出す
* load:loadから呼び出されるload関数を作り、関数ckj00:uninstall/installを呼び出す

# 推奨事項
* IMP-Docのdeclareされてないtag, storage等を使用しない
* 可読性の向上のために最低限IMP-Docの関数ヘッダーと関数アノテーションをつける。
* IMP: Interoperable Module Protocolに従う
* mc datapacks conventionに従う

# その他
[The Sky Blockのコーティング規則](https://github.com/TheSkyBlock/TheSkyBlock/wiki/convetion)はかなり参考になるよ。というか参考にしたよ