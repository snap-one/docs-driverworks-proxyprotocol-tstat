## OUTDOOR\_TEMPERATURE\_CHANGED

Used to inform the proxy that the outdoor temperature has changed.


### Name

`OUTDOOR_TEMPERATURE_CHANGED ()` 


| Parameter   | Type | Description                                                                                               |
| ----------- | ---- | --------------------------------------------------------------------------------------------------------- |
| TEMPERATURE | NUM  | Required. New outdoor temperature value.                                                                  |
| SCALE       | STR  | Required. The scale being used for the temperature. The values allowed are KELVIN, K, CELSIUS, C, FAHRENHEIT, or F. |


### Lua example

```lua
local Params = {
    TEMPERATURE = tostring(41.5),
    SCALE = "FAHRENHEIT"
}

C4:SendToProxy(bindingID, "OUTDOOR_TEMPERATURE_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("OUTDOOR_TEMPERATURE_CHANGED", Params, BindingID)
```


### Returns

`None`


