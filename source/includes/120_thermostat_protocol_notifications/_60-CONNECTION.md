## CONNECTION

Notification that should be sent to the proxy when the connected state changes.


### Name

`CONNECTION ()`


| Parameter | Type | Description                          |
| --------- | ---- | ------------------------------------ |
| CONNECTED | BOOL | Required. true/false.                |

When the notification is received the proxy:

- Updates the connected state (variable `IS_CONNECTED`) and sends it to the UI as `is_connected`.
- Sends `VALUE_INITIALIZE` (status "Last Known") to the temperature, outdoor temperature and humidity bindings if connected, or `VALUE_UNAVAILABLE` (status "Offline") if not.
- If connected and `can_preset` or `can_fixed_schedule_and_presets` is true, sends the presets to the protocol driver.
- If connected and `can_preset_schedule` is true, sends the preset events to the protocol driver and forces the current event out.


### Lua example

```lua
local Params = {
    CONNECTED = tostring(true)
}

C4:SendToProxy(bindingID, "CONNECTION", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("CONNECTION", Params, BindingID)
```


### Returns

`None`
