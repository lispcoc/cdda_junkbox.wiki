### 地面のアイテムを取得する
map_stackクラスとitem_stack_iteratorクラスを使う。<br>
以下は隣接する床から人間の死体(human_flesh)を探すコード。
```lua
function get_item_on_floor(p)
    for delta_x = -1, 1 do
        for delta_y = -1, 1 do
            local tpoint = tripoint(p.x + delta_x, p.y + delta_y, p.z)
            local stack = map:i_at(tpoint)
            local iter = stack:cppbegin()
            while iter ~= stack:cppend() and not corpse do
                local tmp = iter:elem()
                if tmp:is_corpse() then
                    if tmp:get_mtype():get_meat_itype() == "human_flesh" then
                        return tmp, tpoint
                    end
                end
                iter:inc()
            end
        end
    end
    return nil, nil
end
```
### 足下の地形を取得する
※動作未確認なので間違いがあるかも<br>
名前の取得は以下のようにternameで可能。
```lua
local terrain_name = map:tername(player:pos())
```
idの文字列を取得するときは以下のようにterでter_idを取得し、そこからget_terrain_typeでter_tクラスを生成する必要がある。(ter_idの実体はint型のため)<br>
```lua
local terrain_int_id = map:ter(player:pos()):to_i()
local terrain = get_terrain_type(terrain_int_id)
local terrain_str_id = terrain.id:str()
```
