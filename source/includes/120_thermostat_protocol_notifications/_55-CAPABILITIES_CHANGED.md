## CAPABILITIES\_CHANGED

Tells the proxy that the driver's capabilities have changed, so it should pick up the configuration again.

When it is received the proxy re-registers its variables and sends the thermostat info and settings to the UI. It has no parameters.


### Name

`CAPABILITIES_CHANGED ()`


| Parameter | Type | Description                          |
| --------- | ---- | ------------------------------------ |
| none      | None | This notification has no parameters. |


### Lua example

```lua
local Params = {}

C4:SendToProxy(bindingID, "CAPABILITIES_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("CAPABILITIES_CHANGED", Params, BindingID)
```


### Returns

`None`
