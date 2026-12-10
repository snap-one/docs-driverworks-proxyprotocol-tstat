## FAN\_ENGAGED

Used to inform the proxy if the fan is running. Changes a hidden analog variable only. It does not change `FAN_STATE`.


### Name

`FAN_ENGAGED ()`


| Parameter | Type | Description                      |
| --------- | ---- | -------------------------------- |
| ENGAGED   | BOOL | Required. If the fan is engaged. |


### Lua example

```lua
local Params = {
    ENGAGED = tostring(true)
}

C4:SendToProxy(bindingID, "FAN_ENGAGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("FAN_ENGAGED", Params, BindingID)
```


### Returns

`None`
