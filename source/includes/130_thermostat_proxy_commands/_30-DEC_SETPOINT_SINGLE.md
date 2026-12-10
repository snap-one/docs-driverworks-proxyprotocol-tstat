## DEC\_SETPOINT\_SINGLE

Decreases the single setpoint. This command is handled by the proxy.

If `can_inc_dec_setpoints` is true, the proxy sends a `DEC_SETPOINT_SINGLE` command to the protocol driver. 

If `can_inc_dec_setpoints` is false, the proxy calculates the new setpoint locally based on the configured resolution and then sends a `SET_SETPOINT_SINGLE` command to the protocol driver with the updated setpoint value.

When the thermostat is in Fahrenheit mode, the decrement is based on [`setpoint_single_resolution_f`][1] (typically 1). When it is in Celsius mode, the decrement is based on [`setpoint_single_resolution_c`][2] (typically 1). These are dynamic capabilities: the protocol driver can change them at runtime with the [`SINGLE_SETPOINT_RESOLUTION_F`][3] and [`SINGLE_SETPOINT_RESOLUTION_C`][4] notifications.


### Name

`DEC_SETPOINT_SINGLE ()`


### Parameter

`None`


### Command Sent to Protocol Driver

If `can_inc_dec_setpoints` is true: `DEC_SETPOINT_SINGLE`
If `can_inc_dec_setpoints` is false: `SET_SETPOINT_SINGLE` with the calculated new setpoint value


### Notification

When the thermostat actually changes the setpoint, the protocol driver should send back a notification in the form:

- `SETPOINT_CHANGED`
- Parameters:
    - `SETPOINT`
    - `SCALE`

See the thermostat setpoint notification documentation for the exact parameter details and valid values.


### Returns

`None`

[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-capabilities-thermostat-capabilities-setpoint_single_resolution_f
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-capabilities-thermostat-capabilities-setpoint_single_resolution_c
[3]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-dynamic-notifications-single_setpoint_resolution_f
[4]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-dynamic-notifications-single_setpoint_resolution_c



