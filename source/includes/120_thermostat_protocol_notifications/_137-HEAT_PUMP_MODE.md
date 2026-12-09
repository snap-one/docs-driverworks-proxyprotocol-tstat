## HEAT\_PUMP\_MODE

Used to inform the proxy if the thermostat has a heat pump. Changes the variable `HEATPUMP` (ID = 1124). It does not change the `has_heat_pump` capability.


### Name

`HEAT_PUMP_MODE ()`


| Parameter     | Type | Description                              |
| ------------- | ---- | ---------------------------------------- |
| HAS_HEAT_PUMP | BOOL | Required. If the thermostat has a heat pump. |


### Lua example

```lua
local Params = {
    HAS_HEAT_PUMP = tostring(true)
}

C4:SendToProxy(bindingID, "HEAT_PUMP_MODE", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("HEAT_PUMP_MODE", Params, BindingID)
```


### Returns

`None`
