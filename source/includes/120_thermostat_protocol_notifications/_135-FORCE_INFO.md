## FORCE_INFO

A no-payload trigger that tells the thermostat proxy to refresh the current UI state from its internal values. When a proxy receives a `FORCE_INFO` notification, it re-sends its current values to the UI and sets the matching variables, so the display stays synchronized without requiring a separate variable-specific notification.

### Name

`FORCE_INFO ()`

| Parameter | Type | Default | Capability | Description |
| --------- | ---- | ------- | ---------- | ----------- |
| none | None | N/A | N/A | This notification has no payload. It forces the proxy to refresh current information back to the UI. |

### Lua example
```lua
local Params = {}

C4:SendToProxy(bindingID, "FORCE_INFO", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("FORCE_INFO", Params, BindingID)
```

### What this refreshes

The proxy uses `FORCE_INFO` to push the most recent values for the following items back to the UI and to set the matching variables:

- scale
- current temperature (and the display temperature)
- HVAC mode
- fan mode
- hold mode
- HVAC state
- fan state
- heat setpoint
- cool setpoint
- single setpoint
- outdoor temperature
- humidity and humidity resolution
- humidity mode
- humidity state
- humidify setpoint
- dehumidify setpoint

For hold mode only the mode string is sent. The hold-until date and time are not re-sent.

This is a refresh trigger, not a state-change command. It does not require any parameters and does not update the target device; it simply re-sends the current data from the proxy to the UI.
