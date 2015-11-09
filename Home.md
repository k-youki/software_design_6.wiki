Welcome to the software_design_6 wiki!

# ソフトウェア設計のチームプログラミングのGitです．

### データ構造
Player
* int hp:体力、0になると初期位置にリスポーン（rest_flg→true）
* int x:プレイヤーのX座標
* int y:プレイヤーのy座標
* int dise:プレイヤーが出したサイコロの目の値。移動や攻撃により1ずつ減少
* bool rest_flg:1ターン休みフラグ。Trueのとき、プレイヤーは1ターン休み。

Field
* int map[][]:フィールドの状態を保持(Define→SPACE:0,L_WALL_CORE:1,L_WALL:2,R_WALL_CORE:3,R_WALL:4,L_BASE:5,R_BASE:6,PLAYER1:11,PLAYER2:12,PLAYER3:13,PLAYER4:14)

Wall
* int hp:壁の耐久力、コアを攻撃されると減っていく。0以下になると破壊
* int x:壁のコアのx座標
* int y:壁のコアのy座標

Base
* int hp:本拠地の耐久値
* int x:本拠地のx座標
* int y:本拠地のy座標 
