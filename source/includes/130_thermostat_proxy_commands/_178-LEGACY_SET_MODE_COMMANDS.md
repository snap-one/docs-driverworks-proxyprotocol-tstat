## SET_HVAC_MODE, SET_FAN_MODE and SET_HOLD_MODE

These are legacy commands. They are **NOT** handled by the proxy and are not used by new drivers (see `SET_MODE_HVAC`, `SET_MODE_FAN` and `SET_MODE_HOLD`). The proxy sends them to the protocol driver only when the older (V1) thermostat variables for the HVAC mode, fan mode or hold mode are changed.

### Name

`SET_HVAC_MODE ()`<br>
`SET_FAN_MODE ()`<br>
`SET_HOLD_MODE ()`


| Parameter | Type   | Description                                                   |
| --------- | ------ | ------------------------------------------------------------- |
| MODE      | STRING | The new value of the V1 variable, passed through unchanged.   |


### Command Sent to Protocol Driver

`SET_HVAC_MODE`, `SET_FAN_MODE` or `SET_HOLD_MODE`


### Returns

`None`
