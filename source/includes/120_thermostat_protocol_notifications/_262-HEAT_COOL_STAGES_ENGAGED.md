## PRIMARY\_HEAT

Used to inform the proxy if the primary heat stage is engaged.


### Name

`PRIMARY_HEAT ()`


| Parameter | Type | Description                       |
| --------- | ---- | --------------------------------- |
| ENGAGED   | BOOL | Required. If the stage is engaged. |


### Lua example

```lua
local Params = {
    ENGAGED = tostring(true)
}

C4:SendToProxy(bindingID, "PRIMARY_HEAT", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("PRIMARY_HEAT", Params, BindingID)
```


### Returns

`None`

## SECONDARY\_HEAT

Used to inform the proxy if the secondary heat stage is engaged.


### Name

`SECONDARY_HEAT ()`


| Parameter | Type | Description                       |
| --------- | ---- | --------------------------------- |
| ENGAGED   | BOOL | Required. If the stage is engaged. |


### Lua example

```lua
local Params = {
    ENGAGED = tostring(true)
}

C4:SendToProxy(bindingID, "SECONDARY_HEAT", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("SECONDARY_HEAT", Params, BindingID)
```


### Returns

`None`

## AUXILIARY\_HEAT

Used to inform the proxy if the auxiliary heat stage is engaged.


### Name

`AUXILIARY_HEAT ()`


| Parameter | Type | Description                       |
| --------- | ---- | --------------------------------- |
| ENGAGED   | BOOL | Required. If the stage is engaged. |


### Lua example

```lua
local Params = {
    ENGAGED = tostring(true)
}

C4:SendToProxy(bindingID, "AUXILIARY_HEAT", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("AUXILIARY_HEAT", Params, BindingID)
```


### Returns

`None`

## EMERGENCY\_HEAT

Used to inform the proxy if the emergency heat stage is engaged.


### Name

`EMERGENCY_HEAT ()`


| Parameter | Type | Description                       |
| --------- | ---- | --------------------------------- |
| ENGAGED   | BOOL | Required. If the stage is engaged. |


### Lua example

```lua
local Params = {
    ENGAGED = tostring(true)
}

C4:SendToProxy(bindingID, "EMERGENCY_HEAT", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("EMERGENCY_HEAT", Params, BindingID)
```


### Returns

`None`

## PRIMARY\_COOL

Used to inform the proxy if the primary cool stage is engaged.


### Name

`PRIMARY_COOL ()`


| Parameter | Type | Description                       |
| --------- | ---- | --------------------------------- |
| ENGAGED   | BOOL | Required. If the stage is engaged. |


### Lua example

```lua
local Params = {
    ENGAGED = tostring(true)
}

C4:SendToProxy(bindingID, "PRIMARY_COOL", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("PRIMARY_COOL", Params, BindingID)
```


### Returns

`None`

## SECONDARY\_COOL

Used to inform the proxy if the secondary cool stage is engaged.


### Name

`SECONDARY_COOL ()`


| Parameter | Type | Description                       |
| --------- | ---- | --------------------------------- |
| ENGAGED   | BOOL | Required. If the stage is engaged. |


### Lua example

```lua
local Params = {
    ENGAGED = tostring(true)
}

C4:SendToProxy(bindingID, "SECONDARY_COOL", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("SECONDARY_COOL", Params, BindingID)
```


### Returns

`None`
