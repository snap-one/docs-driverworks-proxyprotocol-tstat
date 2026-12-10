## HAS_HEAT_PUMP

An optional parameter included in a [`DYNAMIC_CAPABILITIES_CHANGED`][1] notification received by the proxy via a `C4:SendToProxy` call. It is a string-based Boolean value (`True`/`False`) used to set the heat pump flag. It is not a capability. When set to `True` or `False`, the proxy updates the `HEATPUMP` variable accordingly. If the parameter is absent or empty, the proxy leaves the capability's current value unchanged. The Default column shows the initial value of the flag, not a value applied when the parameter is omitted.

### Name

`HAS_HEAT_PUMP ()`

| Parameter | Type | Default | Description |
| --------- | ---- | ------- | ----------- |
| HAS_HEAT_PUMP | BOOL | False | True/False. Thermostat is configured as a heat pump. Sets the `HEATPUMP` variable. |

### Lua example
```lua
local HasHeatPump = true

local Params = {
    HAS_HEAT_PUMP = tostring(HasHeatPump)
}

C4:SendToProxy(bindingID, "DYNAMIC_CAPABILITIES_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("DYNAMIC_CAPABILITIES_CHANGED", Params, BindingID)
```



[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-notifications-dynamic_capabilities_changed-tstat
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-capabilities
