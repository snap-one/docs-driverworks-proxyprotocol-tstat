## CAN_PRESET_SCHEDULE

An optional parameter included in a [`DYNAMIC_CAPABILITIES_CHANGED`][1] notification received by the proxy via a `C4:SendToProxy` call. It is a string-based Boolean value (`True`/`False`) used to enable or disable the [`can_preset_schedule`][2] capability. When set to `True`, the thermostat supports preset scheduling; when set to `False`, the capability is disabled. If the parameter is absent or empty, the proxy leaves the capability's current value unchanged. The Default column shows the capability's default, not a value applied when the parameter is omitted.

### Name

`CAN_PRESET_SCHEDULE ()`

| Parameter | Type | Default | Capability | Description |
| --------- | ---- | ------- | ---------- | ----------- |
| CAN_PRESET_SCHEDULE | BOOL | False | [`can_preset_schedule`][2] | True/False. Thermostat supports preset scheduling. |

### Lua example
```lua
local CanPresetSchedule = true

local Params = {
    CAN_PRESET_SCHEDULE = tostring(CanPresetSchedule)
}

C4:SendToProxy(bindingID, "DYNAMIC_CAPABILITIES_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("DYNAMIC_CAPABILITIES_CHANGED", Params, BindingID)
```



[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-notifications-dynamic_capabilities_changed-tstat
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-capabilities
