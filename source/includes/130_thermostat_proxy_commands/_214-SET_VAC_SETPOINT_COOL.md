## SET_VAC_SETPOINT_COOL

Sets the vacation cool setpoint. This command is **NOT** handled by the proxy and must be implemented in the protocol driver. The proxy sends it when the vacation cool setpoint variable is changed.


### Name

`SET_VAC_SETPOINT_COOL ()`


| Parameter | Type | Description                                                                                                         |
| --------- | ---- | ------------------------------------------------------------------------------------------------------------------- |
| KELVIN    | INT  | The vacation cool setpoint in the proxy's Kelvin units (tenths of a kelvin), converted from the thermostat's current scale. This is the only parameter sent. |


### Command Sent to Protocol Driver

`SET_VAC_SETPOINT_COOL`


### Notification

When the thermostat actually changes the vacation setpoints, the protocol driver should send back a `VACATION_SETPOINTS` notification.


### Returns

`None`
