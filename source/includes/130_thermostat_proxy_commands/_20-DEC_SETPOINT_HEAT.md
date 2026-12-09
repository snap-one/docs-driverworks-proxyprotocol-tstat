## DEC\_SETPOINT\_HEAT

Decreases the heat setpoint. This command is handled by the proxy.

If `can_inc_dec_setpoints` is true, the proxy sends an `DEC_SETPOINT_HEAT` command to the protocol driver. 

If `can_inc_dec_setpoints` is false, the proxy calculates the new heat setpoint locally based on the configured resolution and then sends a `SET_SETPOINT_HEAT` command to the protocol driver with the updated value.

When the thermostat is in Fahrenheit mode, the setpoint is decreased by the value in [`setpoint_heat_resolution_f`][1] (typically 1). When it is in Celsius mode, it is decreased by the value in [`setpoint_heat_resolution_c`][2] (typically 1). These are dynamic capabilities: the protocol driver can change them at runtime with the [`HEAT_SETPOINT_RESOLUTION_F`][3] and [`HEAT_SETPOINT_RESOLUTION_C`][4] notifications.


### Name

`DEC_SETPOINT_HEAT ()`


### Parameter

`None`


### Command Sent to Protocol Driver

If `can_inc_dec_setpoints` is true: `DEC_SETPOINT_HEAT`
If `can_inc_dec_setpoints` is false: `SET_SETPOINT_HEAT` with the calculated new setpoint value


### Notification

When the thermostat actually changes the heat setpoint, the protocol driver should send back a notification in the form:

- `HEAT_SETPOINT_CHANGED`
- Parameters:
    - `SETPOINT`
    - `SCALE`


### Returns

`None`

[1]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-capabilities-thermostat-capabilities-setpoint_heat_resolution_f
[2]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-capabilities-thermostat-capabilities-setpoint_heat_resolution_c
[3]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-dynamic-notifications-heat_setpoint_resolution_f
[4]: https://snap-one.github.io/docs-driverworks-proxyprotocol-tstat/#thermostat-dynamic-notifications-heat_setpoint_resolution_c


