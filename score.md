検知用のスコアボードをまとめたモジュール。
そのうち増える。
# 使い方
ckj00:scores/load/内の関数を#load:standardに登録する。
ckj00:scores/tick/内の関数を#ckj00:root/player/postに登録する。
# リスト
ニンジン棒検知
## ckj00_coas
coasはCarrot On A Stickの略。使った検知
## ckj00_sneak
スニークし続けた時間が入っている。
例外的に#ckj00:root/player/preに登録しなければならない。