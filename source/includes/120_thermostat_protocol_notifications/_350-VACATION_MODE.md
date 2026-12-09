## VACATION\_MODE

Used to inform the proxy if the thermostat is in vacation mode. Changes the variables `VACATION_MODE` (ID = 1109) and a hidden analog variable. Fires the event `VACATION_MODE_CHANGED` when the value changes. Sent to the UI as `vacation_mode`.

The proxy ignores this notification if it has no vacation support.


### Name

`VACATION_MODE ()`


| Parameter   | Type | Description                                     |
| ----------- | ---- | ----------------------------------------------- |
| ON_VACATION | BOOL | Required. If the thermostat is in vacation mode. |


### Lua example

```lua
local Params = {
    ON_VACATION = tostring(true)
}

C4:SendToProxy(bindingID, "VACATION_MODE", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("VACATION_MODE", Params, BindingID)
```


### Returns

`None`
