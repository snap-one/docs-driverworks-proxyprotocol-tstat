## QUERY_SETTINGS

Asks the protocol driver to send the thermostat's current settings and state. This command is **NOT** handled by the proxy and must be implemented in the protocol driver.

The proxy sends it each time it finishes loading the driver's capabilities, so the driver can report its current state with notifications.


### Name

`QUERY_SETTINGS ()`


### Parameter

`None`


### Command Sent to Protocol Driver

`QUERY_SETTINGS`


### Notification

The protocol driver should send back the notifications that describe the current state of the thermostat, such as the mode, setpoint and temperature notifications.


### Returns

`None`
