## SET_VAC_SETPOINT_HEAT

Sets the vacation heat setpoint. This command is **NOT** handled by the proxy and must be implemented in the protocol driver. The proxy sends it when the vacation heat setpoint variable is changed.


### Name

`SET_VAC_SETPOINT_HEAT ()`


| Parameter | Type | Description                                                                                                         |
| --------- | ---- | ------------------------------------------------------------------------------------------------------------------- |
| KELVIN    | INT  | The vacation heat setpoint in the proxy's Kelvin units (tenths of a kelvin), converted from the thermostat's current scale. This is the only parameter sent. |


### Command Sent to Protocol Driver

`SET_VAC_SETPOINT_HEAT`


### Notification

When the thermostat actually changes the vacation setpoints, the protocol driver should send back a `VACATION_SETPOINTS` notification.


### Returns

`None`
