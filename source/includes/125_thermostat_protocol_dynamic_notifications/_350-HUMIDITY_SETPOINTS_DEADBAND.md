## HUMIDITY_SETPOINTS_DEADBAND

An optional parameter included in a [`DYNAMIC_CAPABILITIES_CHANGED`][1] notification received by the proxy via a `C4:SendToProxy` call. It is a string-based integer value used to update the humidity setpoint deadband. The value is passed through the payload as a string representation of the number and is applied to the corresponding [`setpoint_humidity_deadband`][2] capability. If the parameter is absent or empty, the proxy leaves the capability's current value unchanged. The Default column shows the capability's default, not a value applied when the parameter is omitted.

### Name

`HUMIDITY_SETPOINTS_DEADBAND ()`

| Parameter                   | Type | Default | Capability                        | Range | Description                                           |
| --------------------------- | ---- | ------- | --------------------------------- | ----- | ----------------------------------------------------- |
| HUMIDITY_SETPOINTS_DEADBAND | INT  | 10      | [`setpoint_humidity_deadband`][2] |       | What the deadband between humidify and dehumidify is. |

### Lua example
```lua
local HumiditySetpointsDeadband = 2

local Params = {
    HUMIDITY_SETPOINTS_DEADBAND = tostring(HumiditySetpointsDeadband)
}

C4:SendToProxy(bindingID, "DYNAMIC_CAPABILITIES_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("DYNAMIC_CAPABILITIES_CHANGED", Params, BindingID)
```



[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-notifications-dynamic_capabilities_changed-tstat
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-capabilities
