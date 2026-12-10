## INC\_SETPOINT\_COOL

Increases the cool setpoint. This command is handled by the proxy.

If `can_inc_dec_setpoints` is true, the proxy sends an `INC_SETPOINT_COOL` command to the protocol driver. 

If `can_inc_dec_setpoints` is false, the proxy calculates the new cool setpoint locally based on the configured resolution and then sends a `SET_SETPOINT_COOL` command to the protocol driver with the updated value.

When the thermostat is in Fahrenheit mode, the increment is based on [`setpoint_cool_resolution_f`][1] (typically 1). When it is in Celsius mode, the increment is based on [`setpoint_cool_resolution_c`][2] (typically 1). These are dynamic capabilities: the protocol driver can change them at runtime with the [`COOL_SETPOINT_RESOLUTION_F`][3] and [`COOL_SETPOINT_RESOLUTION_C`][4] notifications.


### Name

`INC_SETPOINT_COOL ()`


### Parameter

`None`


### Command Sent to Protocol Driver

If `can_inc_dec_setpoints` is true: `INC_SETPOINT_COOL`
If `can_inc_dec_setpoints` is false: `SET_SETPOINT_COOL` with the calculated new setpoint value


### Notification

When the thermostat actually changes the cool setpoint, the protocol driver should send back a notification in the form:

- `COOL_SETPOINT_CHANGED`
- Parameters:
    - `SETPOINT`
    - `SCALE`

See the `COOL_SETPOINT_CHANGED` notification documentation for the exact parameter details and valid values.

### Returns

`None`

[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-capabilities-thermostat-capabilities-setpoint_cool_resolution_f
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-capabilities-thermostat-capabilities-setpoint_cool_resolution_c
[3]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-dynamic-notifications-cool_setpoint_resolution_f
[4]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-dynamic-notifications-cool_setpoint_resolution_c


