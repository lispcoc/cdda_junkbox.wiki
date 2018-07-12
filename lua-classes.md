***
## gameクラス
### クラスの生成
グローバル変数"g"が最初から定義されています。LUA側から新たに生成することはできません。(する必要もない)

### 関数
#### critter_at(tripoint, [allow_hallucination])
指定したtripointのタイルにクリーチャー(モンスター、NPC、プレイヤー)が存在すれば、そのクリーチャーの持つCreatureクラスを返します。<br>
存在しない場合はnilを返します。<br>
第二引数は幻覚を許可するかどうかを決定し、bool型で与えます。(省略可)<br>
以下のサンプルはプレイヤーの右隣にいるクリーチャーの名前を取得します。
```Lua
local pos = player:pos()
pos.x = pos.x + 1
local creature = g:critter_at(pos)
game.add_msg(creature:disp_name())
```
この関数の本体は[game.cpp](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/src/game.cpp)にあります。
#### handle_liquid(item)
プレイヤーが指定した液体のアイテムを入手(飲む、容器、捨てる等)するメニューを呼び出します。<br>
itemに液体ではないアイテムが渡された場合はエラーになります。<br>
メニューを呼び出した時点でLUA側の処理は一旦止まり、プレイヤーの選択を待ちます。<br>
プレイヤーが飲む、容器、捨てるを選んだ場合はtrue、キャンセルした場合はfalseを返します。<br>
以下のサンプルは牛乳の入手メニューを呼び出します。
```Lua
local calendar = game.get_calendar_turn()
local milk = item("milk", calendar:get_turn(), 1)
g:handle_liquid(milk)
```
この関数の本体は[game.cpp](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/src/game.cpp)にあります。
***
