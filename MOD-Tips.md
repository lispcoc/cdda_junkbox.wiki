# MOD作成時のTips
情報は0.C-7568現在のものです。

## アイテムのJson属性値についての解説
OPTIONALと書かれているのは必ずしも設定する必要のないもの。
### 基本編
#### type
```json
"type" : "GENERIC",
```
アイテムの種別を示す。<br>
これによって特定の属性が使えたり使えなくなったりする。<br>
※ゲームの表示上の分類とは関係ない？要調査。<br>
| 値 | 説明 |
| ---- | ---- |
| GENERIC | 特別な属性を持たないプレーンなアイテム。布とか端切れ(革)のような素材や、ツールとしての性能を持たない近接武器が主にこれにあたる。 |
| AMMO | 弾薬。 |
| MAGAZINE | 弾倉。銃の弾倉のほかUPSなども含まれる。 |
| ARMOR | 防具。 |
| BOOK | 本。一般書物、学習書(レシピ本)、武術書など。 |
| COMESTIBLE | 消耗品。薬品・食物など。 |
| CONTAINER | 容器。 |
| GUN | 銃。ハンドガン、ショットガン、ライフル等。 |
| GUNMOD | 銃器用MOD。 |
| TOOL | ツール類。ドライバーや溶接機など。 |
#### id
```json
"id" : "socks",
```
#### name
#### name_plural
```json
"name" : "socks",
"name_plural" : "pairs of socks", // OPTIONAL
```
ゲーム中で表示される名称。name_pluralは複数形だが、日本語ではあまり使う機会はないかも。

#### container
```json
"container" : "null", // OPTIONAL
```
アイテムのスポーン時に格納する容器のアイテムID。<br>
ペットボトルを指定すれば、ペットボトルに入った状態でスポーンする。

#### color
#### symbol
```json
"color" : "blue",
"symbol" : "[",
```
コンソールモードで表示されるシンボルの文字と文字色。<br>
タイル環境でも使うことがあるので設定しておこう。

#### description
```json
"description" : "Socks. Put 'em on your feet.",
```
#### phase
```json
"phase" : "solid", // OPTIONAL
```
アイテムの形状。省略するとsolid(固体)になる。液体にしたい場合はliquidを設定する。

#### weight
```json
"weight" : 350,
```
質量。単位はグラム。

#### volume
```json
"volume" : 1,
```
容積。単位は0.25リットル。以下のような1ml単位の指定もできる。
```json
 "volume": "2ml",
```
#### integral_volume
```json
"integral_volume" : 0, // OPTIONAL
```
ほかのアイテムに内蔵した際に容積をどれだけ増やすか。ツール用MODや銃器用MODなど用。<br>
指定方法はvolumeと同じ。
#### rigid
```json
"rigid": false, // OPTIONAL
```
容器に対し指定する。falseにすると容積および動作制限が内容量と比例するようになる。<br>
省略した場合はtrueになる模様。
#### price
```json
"price" : 100, // OPTIONAL
```
価値。NPCとの取引との際に参照される。省略すると0になる？

#### material
```json
"material" : ["COTTON"], //OPTIONAL 
```
アイテムの素材。<br>
切断時に得られるアイテムの種類や、燃えやすさ、防具にした際の防御力など様々な要素に影響する。<br>
省略すると素材はなしになる？<br>
複数指定する場合は以下のように書く。1つだけ指定する場合はカッコ[]は必須ではないが、記法を統一する意味で付けたほうが良いだろう。
```json
"material" : [ "veggy", "cotton" ], //OPTIONAL 
```

#### cutting
#### bashing
```json
"cutting" : 0, // (Optional, default = 0)
"bashing" : -5, // (Optional, default = 0)
```
攻撃力。それぞれ斬撃、打撃の値を表す。省略すると0になる。<br>
すべてのアイテムは武器にした際の攻撃力を持つ。

#### to_hit
```json
"to_hit" : 0, // (Optional, default = 0)
```
命中修正。省略すると0になる。<br>
効果はおおよそプラス・マイナス1につきスキル1上昇・下降程度。

#### flags
```json
"flags" : ["VARSIZE"], //OPTIONAL
```
アイテムのフラグ。設定したフラグの内容によってアイテムが様々な特殊効果を持つ。複数指定可。<br>
特殊効果の内容については書ききれないので別の項で扱う。
#### magazine_well
```json
"magazine_well" : 0, // (Optional, default = 0)
```
設定すると弾倉を装着した際に容積の増加を軽減する。

#### magazines
```json
"magazines" : [
    [ "9mm", [ "glockmag" ] ],
    [ "45", [ "m1911mag", "m1911bigmag" ] ],
], // OPTIONAL
```
装着可能な弾倉。第一項が弾薬の種別で、第二項が具体的に適用できる弾倉。複数指定可。

#### explode_in_fire
```json
"explode_in_fire" : true, // OPTIONAL
```
燃えた際に爆発を引き起こすか。省略すると爆発しない？
#### explosion
```json
"explosion": {
    "power" : 10,
    "distance_factor" : 0.9,
    "fire" : true,
    "shrapnel" : {
        "count" : 10,
        "mass" : 10,
        "recovery" : 10,
        "drop" : "nail"
    }
},
```
爆発した際にどのような爆発を起こすかのデータ。<br>
※よくわからないので調べてから詳細書きます。

### 応用編

### 発展編

### パワーアーマーの効果
着用するアイテムにpower_armorのフラグがついている場合、以下の効果がある。<br>
（ソースコード見ただけで検証してないので間違ってる部分はあるかも）
* パワーアーマーが有効化されている場合は動作制限が-40される。
* 胴体(TORSO)に装備するパワーアーマーの胴装備と同時に装備できないらしい。
* パワーアーマー同士は同じ部位に装備できない。
* 放射能への抵抗を持つ。
* 傷つきにくい。(STURDYフラグと同じ)
* 酸性雨の影響を受けない。
* 素材による補強ができない。

### 素材による補強の効果
ケブラーや革、布、毛皮で装備を補強すると、以下の効果が得られる。
#### ケブラー・革
アイテムの内部フラグにそれぞれkevlar_padded, leather_paddedが追加される。<br>
このフラグが立っていると以下の効果がある。(素材の厚さは、Jsonで定義されているmaterial_thicknessの値。隠しパラメータ)
* 動作制限が[2 * 素材の厚さ * 被覆率]だけ上昇する。(切り上げ)
* 斬撃耐性がケブラーの場合は[素材の厚さ * 2]、革の場合は[素材の厚さ * 1]上昇する。<br>
  (防具がダメージを受けている場合はそれに比例して上昇量が下がる)
* 打撃耐性が[素材の厚さ * 1]上昇する。(防具がダメージを受けている場合はそれに比例して上昇量が下がる)
#### 布・毛皮
* 暖かさが、布の場合は[35 * 被覆率]、毛皮の場合は[20 * 被覆率]だけ上昇する。
* 動作制限が、布の場合は[1 + 3 * 被覆率]、毛皮の場合は[1 + 4 * 被覆率]だけ上昇する。
