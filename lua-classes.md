## gameクラス
### クラスの生成
グローバル変数"g"が最初から定義されています。LUA側から新たに生成することはできません。(する必要もない)

### 関数
##### critter_at(tripoint)
指定したtripointのタイルにクリーチャー(モンスター、NPC、プレイヤー)が存在すれば、そのクリーチャーの持つCreatureクラスを返します。<br>
存在しない場合はnilを返します。<br>
以下のサンプルはプレイヤーの右隣にいるクリーチャーの名前を取得します。
```Lua
local pos = player:pos()
pos.x = pos.x + 1
local creature = g:critter_at(pos)
game.add_msg(creature:disp_name())
```
