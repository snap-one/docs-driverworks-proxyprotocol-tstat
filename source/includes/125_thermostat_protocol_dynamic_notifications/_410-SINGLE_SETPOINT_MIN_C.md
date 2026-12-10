## SINGLE_SETPOINT_MIN_C

An optional parameter included in a [`DYNAMIC_CAPABILITIES_CHANGED`][1] notification received by the proxy via a `C4:SendToProxy` call. It is a string-based decimal value used to update the minimum single setpoint in Celsius. The value is passed through the payload as a string representation of the number and is applied to the corresponding [`setpoint_single_min_c`][2] capability. If the parameter is absent or empty, the proxy leaves the capability's current value unchanged. The Default column shows the capability's default, not a value applied when the parameter is omitted.

### Name

`SINGLE_SETPOINT_MIN_C ()`

| Parameter             | Type | Default | Capability                   | Range                                    | Description                         |
| --------------------- | ---- | ------- | ---------------------------- | ---------------------------------------- | ----------------------------------- |
| SINGLE_SETPOINT_MIN_C | DOUBLE | 5       | [`setpoint_single_min_c`][2] | Any number; see below | Minimum single setpoint in Celsius. |

The proxy uses the lower of the Fahrenheit and Celsius minimums and the higher of the Fahrenheit and Celsius maximums as the range. If the resulting minimum is not below the maximum, the proxy ignores the update.

### Lua example
```lua
local SingleSetpointMinC = 4

local Params = {
    SINGLE_SETPOINT_MIN_C = tostring(SingleSetpointMinC)
}

C4:SendToProxy(bindingID, "DYNAMIC_CAPABILITIES_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("DYNAMIC_CAPABILITIES_CHANGED", Params, BindingID)
```



[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-notifications-dynamic_capabilities_changed-tstat
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-capabilities
