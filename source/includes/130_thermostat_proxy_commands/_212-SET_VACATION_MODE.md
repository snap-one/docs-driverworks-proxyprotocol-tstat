## SET_VACATION_MODE

Turns vacation mode on or off. This command is **NOT** handled by the proxy and must be implemented in the protocol driver. The proxy sends it when the vacation mode variable is changed.


### Name

`SET_VACATION_MODE ()`


| Parameter | Type   | Description                      |
| --------- | ------ | -------------------------------- |
| MODE      | STRING | `On` or `Off`.                   |


### Command Sent to Protocol Driver

`SET_VACATION_MODE`


### Notification

When the thermostat actually changes vacation mode, the protocol driver should send back a `VACATION_MODE` notification.


### Returns

`None`
