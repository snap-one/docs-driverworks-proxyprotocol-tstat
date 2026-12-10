## SET_SETPOINT_HEAT

Sets the heat setpoint.

### Name

`SET_SETPOINT_HEAT ()`

### Parameters

| Parameter    | Type  | Description                                                                        |
| ------------ | ----- | ---------------------------------------------------------------------------------- |
| `FAHRENHEIT` | LEVEL | Optional. Heat setpoint in Fahrenheit.                                             |
| `CELSIUS`    | LEVEL | Optional. Heat setpoint in Celsius.                                                |
| `KELVIN`     | INT   | Optional. Setpoint in the proxy's Kelvin units (tenths of a kelvin). `FAHRENHEIT` or `CELSIUS` is preferred. |

### Notes

- `FAHRENHEIT` or `CELSIUS` is the preferred parameter. `KELVIN` is also accepted.
- At least one of `FAHRENHEIT`, `CELSIUS` or `KELVIN` must be supplied, otherwise the command is ignored. If more than one is supplied, `CELSIUS` wins over `FAHRENHEIT`, which wins over `KELVIN`.
- The proxy clamps the requested value to the minimum and maximum of the heat setpoint.
- If the thermostat supports both Fahrenheit and Celsius, the proxy accepts whichever scale is provided and converts as needed.


### Command Sent to Protocol Driver

`SET_SETPOINT_HEAT` - sends the clamped heat setpoint to the protocol driver. The same command, with the same parameters, is sent when the proxy calculates the value itself (see `INC_SETPOINT_HEAT` and `DEC_SETPOINT_HEAT` when `can_inc_dec_setpoints` is false).

| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| `FAHRENHEIT` | STRING | The setpoint in Fahrenheit, as a decimal string. Always sent. |
| `CELSIUS`    | STRING | The setpoint in Celsius, as a decimal string. Always sent. |
| `SETPOINT`   | INT    | The setpoint in the thermostat's current scale. Sent for heat and cool, including the inc/dec fallback. |
| `KELVIN`     | INT    | The setpoint in the proxy's Kelvin units (tenths of a kelvin). Always sent. Use `FAHRENHEIT` or `CELSIUS` instead where possible. |

### Returns

`None`
