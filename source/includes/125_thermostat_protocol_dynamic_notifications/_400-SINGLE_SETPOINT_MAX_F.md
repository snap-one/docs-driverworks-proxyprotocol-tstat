## SINGLE_SETPOINT_MAX_F

An optional parameter included in a [`DYNAMIC_CAPABILITIES_CHANGED`][1] notification received by the proxy via a `C4:SendToProxy` call. It is a string-based decimal value used to update the maximum single setpoint in Fahrenheit. The value is passed through the payload as a string representation of the number and is applied to the corresponding [`setpoint_single_max_f`][2] capability. If the parameter is absent or empty, the proxy leaves the capability's current value unchanged. The Default column shows the capability's default, not a value applied when the parameter is omitted.

### Name

`SINGLE_SETPOINT_MAX_F ()`

| Parameter             | Type | Default | Capability                   | Range                                    | Description                            |
| --------------------- | ---- | ------- | ---------------------------- | ---------------------------------------- | -------------------------------------- |
| SINGLE_SETPOINT_MAX_F | DOUBLE | 90      | [`setpoint_single_max_f`][2] | Any number; see below | Maximum single setpoint in Fahrenheit. |

The proxy uses the lower of the Fahrenheit and Celsius minimums and the higher of the Fahrenheit and Celsius maximums as the range. If the resulting minimum is not below the maximum, the proxy ignores the update.

### Lua example
```lua
local SingleSetpointMaxF = 90

local Params = {
    SINGLE_SETPOINT_MAX_F = tostring(SingleSetpointMaxF)
}

C4:SendToProxy(bindingID, "DYNAMIC_CAPABILITIES_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("DYNAMIC_CAPABILITIES_CHANGED", Params, BindingID)
```



[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-notifications-dynamic_capabilities_changed-tstat
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-capabilities
