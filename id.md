プレイヤーのID登録を行うモジュール。

眷属エンティティが持ち主のプレイヤーを識別するときによく使う。

最近UUIDを直接スコアボードに入れられるようになったがそれは面倒なのでまだまだ現役。

ちなみに私が一番最初に作ったデータパックである。

ちぇん氏に[教えてもらった](https://forum.civa.jp/viewtopic.php?f=6&t=200)。

今の所プレイヤー限定だが、IDの再利用ができるエンティティ用も考え中
# 使い方
- #load:standardにckj00:id/loadを登録
- ckj00:root/player/preにckj00:id/tickを登録
- ckj00:uninstallにckj00:id/uninstasllを登録
- プレイヤーIDはスコアボードckj00.idの@sに入っている