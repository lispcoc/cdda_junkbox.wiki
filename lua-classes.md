***
## gameクラス
ゲームのコア部分を統括するクラスです。UIの制御、クリーチャーの生成など様々な機能を持ちます。

### クラスの生成
グローバル変数"g"が最初から定義されています。LUA側から新たに生成することはできません。(する必要もない)

### 関数
#### critter_at(tripoint, [allow_hallucination])
指定したtripointのタイルにクリーチャー(モンスター、NPC、プレイヤー)が存在すれば、そのクリーチャーを指すCreatureクラスを返します。<br>
存在しない場合はnilを返します。<br>
allow_hallucinationは対象のクリーチャーとして幻覚を許可するかどうかを決定し、bool型で与えます。(省略可)<br>
以下のサンプルはプレイヤーの右隣にいるクリーチャーの名前を取得します。
```Lua
local pos = player:pos()
pos.x = pos.x + 1
local creature = g:critter_at(pos)
game.add_msg(creature:disp_name())
```
この関数の本体は[game.cpp](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/src/game.cpp)にあります。
#### handle_liquid(item)
プレイヤーが指定したitemで指定したものを入手(飲む、容器、捨てる等)するメニューを呼び出します。<br>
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
## mapクラス

### クラスの生成
現在のマップを表すグローバル変数"map"が最初から定義されています。LUA側から新たに生成することはできません。

### 関数
#### place_npc(x, y, type)
typeの内容に沿ったNPCを生成します。<br>
x, yにはそれぞれ生成先となるマップ内のx, y座標、typeにはnpc_template_idクラスを渡します。<br>
生成に成功した場合は、そのNPCのID(playerクラスのgetID関数で得られるもの)を返します。<br>
生成に失敗した場合は-1を返します。<br>
この関数の本体は[mapgen.cpp](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/src/mapgen.cpp)にあります。

***

## Characterクラス
クリーチャーのうち、キャラクターを表すクラスです。(現状では実質的にキャラクター=プレイヤーorNPCですが)<br>
Creatureクラスのサブクラスであり、Creatureクラスが持つ変数や関数と同じものが使えるほか、Characterに特有の変数や関数を持ちます。<br>

### クラスの生成
CharacterクラスはLUA側から新たに生成することはできません。あくまでplayerクラスへの繋ぎとして存在します。<br>

### 関数

***

## playerクラス
キャラクターのうち、プレイヤーおよびNPCを表すクラスです。<br>
Characterクラスのサブクラスであり、Characterクラスが持つ変数や関数と同じものが使えるほか、playerに特有の変数や関数を持ちます。<br>
また、引数としてCharacterクラスが求められた場合にはplayerクラスを渡すことも可能です。（逆は不可）<br>
### クラスの生成
グローバル変数"player"が最初から定義されています。これは操作するプレイヤーの情報を表すクラスです。<br>
プレイヤーではないNPCに対しこのクラスを得たい場合は、少し裏技的な手順が必要であり、以下のコードで得ることができます。
```Lua
local pos = tripoint(x, y, z) -- x, y, zはNPCの座標
local npc = g:critter_at(pos)
if npc:is_npc() then
  npc = debug.setmetatable(npc, debug.getmetatable(player))
else
  npc = nil
end
```
上のコードではまずNPCに対するCreatureクラスを取得し、それに付帯しているメタテーブル(LUAのオブジェクト情報を表すもの)をplayerのものと入れ替えることで、NPCに対するplayerクラスを得ています。<br>
当然ですが、playerクラスに適さないモンスター等に対してこれを行うと不具合が発生するので注意しましょう。<br>
### 関数

***
