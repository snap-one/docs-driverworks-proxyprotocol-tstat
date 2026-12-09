## CALIBRATION\_CHANGED

Used to inform the proxy of the temperature calibration (offset) setting of the thermostat. Changes the variable `CALIBRATION` (ID = 1129).


### Name

`CALIBRATION_CHANGED ()`


| Parameter   | Type | Description                                          |
| ----------- | ---- | ---------------------------------------------------- |
| CALIBRATION | INT  | Required. The calibration value, read as an integer. |


### Lua example

```lua
local Params = {
    CALIBRATION = tostring(2)
}

C4:SendToProxy(bindingID, "CALIBRATION_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("CALIBRATION_CHANGED", Params, BindingID)
```


### Returns

`None`
