## PRIMARY\_HEAT\_SOURCE

Used to inform the proxy of the name of the primary heat source. Changes the variable `PRIMARY_HEAT_SOURCE` (ID = 1125).


### Name

`PRIMARY_HEAT_SOURCE ()`


| Parameter | Type | Description                  |
| --------- | ---- | ---------------------------- |
| NAME      | STR  | Required. Name of the primary heat source. |


### Lua example

```lua
local Params = {
    NAME = "Heat Pump"
}

C4:SendToProxy(bindingID, "PRIMARY_HEAT_SOURCE", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("PRIMARY_HEAT_SOURCE", Params, BindingID)
```


### Returns

`None`

## AUXILIARY\_HEAT\_SOURCE

Used to inform the proxy of the name of the auxiliary heat source. Changes the variable `AUXILIARY_HEAT_SOURCE` (ID = 1126).


### Name

`AUXILIARY_HEAT_SOURCE ()`


| Parameter | Type | Description                  |
| --------- | ---- | ---------------------------- |
| NAME      | STR  | Required. Name of the auxiliary heat source. |


### Lua example

```lua
local Params = {
    NAME = "Electric Strip"
}

C4:SendToProxy(bindingID, "AUXILIARY_HEAT_SOURCE", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("AUXILIARY_HEAT_SOURCE", Params, BindingID)
```


### Returns

`None`

## EMERGENCY\_HEAT\_SOURCE

Used to inform the proxy of the name of the emergency heat source. Changes the variable `EMERGENCY_HEAT_SOURCE` (ID = 1127).


### Name

`EMERGENCY_HEAT_SOURCE ()`


| Parameter | Type | Description                  |
| --------- | ---- | ---------------------------- |
| NAME      | STR  | Required. Name of the emergency heat source. |


### Lua example

```lua
local Params = {
    NAME = "Electric Strip"
}

C4:SendToProxy(bindingID, "EMERGENCY_HEAT_SOURCE", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("EMERGENCY_HEAT_SOURCE", Params, BindingID)
```


### Returns

`None`

## REVERSING\_VALVE

Used to inform the proxy of the state name of the reversing valve. Changes the variable `REVERSING_VALVE` (ID = 1128).


### Name

`REVERSING_VALVE ()`


| Parameter | Type | Description                  |
| --------- | ---- | ---------------------------- |
| NAME      | STR  | Required. Name of the reversing valve state. |


### Lua example

```lua
local Params = {
    NAME = "Heating"
}

C4:SendToProxy(bindingID, "REVERSING_VALVE", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("REVERSING_VALVE", Params, BindingID)
```


### Returns

`None`
