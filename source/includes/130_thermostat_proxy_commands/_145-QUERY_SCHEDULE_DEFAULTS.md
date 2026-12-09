## QUERY_SCHEDULE_DEFAULTS

Asks the protocol driver for its default schedule. This command is **NOT** handled by the proxy and must be implemented in the protocol driver. It applies to drivers that use a dynamic schedule, that is, drivers without a static `schedule_default` capability.

The proxy sends it once, after the driver has started, when the proxy has no saved schedule for the thermostat (or only an empty, disabled one).


### Name

`QUERY_SCHEDULE_DEFAULTS ()`


### Parameter

`None`


### Command Sent to Protocol Driver

`QUERY_SCHEDULE_DEFAULTS`


### Returns

`None`
