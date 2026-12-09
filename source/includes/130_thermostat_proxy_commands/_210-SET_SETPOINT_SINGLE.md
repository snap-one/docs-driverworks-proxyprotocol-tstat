## SET_SETPOINT_SINGLE

Sets the single setpoint.

### Name

`SET_SETPOINT_SINGLE ()`

### Parameters

| Parameter    | Type  | Description                                                                          |
| ------------ | ----- | ------------------------------------------------------------------------------------ |
| `KELVIN`     | INT   | Optional. Setpoint in the proxy's Kelvin units (tenths of a kelvin). |
| `FAHRENHEIT` | LEVEL | Optional. Single setpoint in Fahrenheit.                                             |
| `CELSIUS`    | LEVEL | Optional. Single setpoint in Celsius.                                                |

### Notes

- At least one of `KELVIN`, `FAHRENHEIT` or `CELSIUS` must be supplied, otherwise the command is ignored. If more than one is supplied, `CELSIUS` wins over `FAHRENHEIT`, which wins over `KELVIN`.
- The proxy clamps the requested value to the minimum and maximum of the single setpoint.
- If the thermostat supports both Fahrenheit and Celsius, the proxy accepts whichever scale is provided and converts as needed.
- This command is used for thermostats that expose a single active setpoint rather than separate heat/cool setpoints.

### Command Sent to Protocol Driver

`SET_SETPOINT_SINGLE` - sends the clamped single setpoint to the protocol driver. The same command is sent when the proxy calculates the value itself (see `INC_SETPOINT_SINGLE` and `DEC_SETPOINT_SINGLE` when `can_inc_dec_setpoints` is false).

| Parameter    | Type   | Description |
| ------------ | ------ | ----------- |
| `KELVIN`     | INT    | The setpoint in the proxy's Kelvin units (tenths of a kelvin). Always sent. |
| `FAHRENHEIT` | STRING | The setpoint in Fahrenheit, as a decimal string. Always sent. |
| `CELSIUS`    | STRING | The setpoint in Celsius, as a decimal string. Always sent. |
| `SETPOINT`   | INT    | The setpoint in the thermostat's current scale. Sent only when the proxy calculates the value (the inc/dec fallback). Not sent when the command comes from the UI or programming. |

### Returns

`None`
