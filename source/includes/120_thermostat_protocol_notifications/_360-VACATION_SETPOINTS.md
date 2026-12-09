## VACATION\_SETPOINTS

Used to inform the proxy of the heat and cool setpoints used in vacation mode. Changes the variables `VACATION_HEAT_SETPOINT` (ID = 1110) and `VACATION_COOL_SETPOINT` (ID = 1111). Only a setpoint that has changed is updated and sent to the UI.

The proxy ignores this notification if it has no vacation support.


### Name

`VACATION_SETPOINTS ()`


| Parameter        | Type | Description                                                                                 |
| ---------------- | ---- | ------------------------------------------------------------------------------------------- |
| VAC_HEAT_SETPOINT | NUM  | Required. The vacation heat setpoint.                                                       |
| VAC_COOL_SETPOINT | NUM  | Required. The vacation cool setpoint.                                                       |
| UNITS            | STR  | Optional. The scale of the setpoints, for example FAHRENHEIT or CELSIUS. |


### Lua example

```lua
local Params = {
    VAC_HEAT_SETPOINT = tostring(60),
    VAC_COOL_SETPOINT = tostring(85),
    UNITS = "FAHRENHEIT"
}

C4:SendToProxy(bindingID, "VACATION_SETPOINTS", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("VACATION_SETPOINTS", Params, BindingID)
```


### Returns

`None`
