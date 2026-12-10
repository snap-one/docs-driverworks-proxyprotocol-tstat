## OUTDOOR_TEMPERATURE_RESOLUTION_F

An optional parameter included in a [`DYNAMIC_CAPABILITIES_CHANGED`][1] notification received by the proxy via a `C4:SendToProxy` call. It is a string-based decimal value (for example `"0.5"`) used to update the outdoor temperature resolution in Fahrenheit. The value is passed through the payload as a string representation of the number and is applied to the corresponding [`outdoor_temperature_resolution_f`][2] capability. If the parameter is absent or empty, the proxy leaves the capability's current value unchanged. The Default column shows the capability's default, not a value applied when the parameter is omitted.

### Name

`OUTDOOR_TEMPERATURE_RESOLUTION_F ()`

| Parameter                        | Type   | Default | Capability                              | Range    | Description                                                     |
| -------------------------------- | ------ | ------- | --------------------------------------- | -------- | --------------------------------------------------------------- |
| OUTDOOR_TEMPERATURE_RESOLUTION_F | DOUBLE | 1       | [`outdoor_temperature_resolution_f`][2] | 0.01-100 | Outdoor temperature resolution in Fahrenheit (ie 1,3,5,10,etc). |

### Lua example
```lua
local OutdoorTemperatureResolutionF = .5

local Params = {
    OUTDOOR_TEMPERATURE_RESOLUTION_F = tostring(OutdoorTemperatureResolutionF)
}

C4:SendToProxy(bindingID, "DYNAMIC_CAPABILITIES_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("DYNAMIC_CAPABILITIES_CHANGED", Params, BindingID)
```



[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-notifications-dynamic_capabilities_changed-tstat
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-capabilities

