## HOLD\_MODE\_CHANGED

Notification that should be sent to the proxy when hold mode has changed. Changes the variables [`HOLD_MODE`][1], [`ANA_HOLDMODE`][2]. Fires event [`HOLD_MODE_CHANGED`][3].


### Name

`HOLD_MODE_CHANGED ()`


| Parameter | Type | Range                 | Description                                                                                                       |
| --------- | ---- | --------------------- | ----------------------------------------------------------------------------------------------------------------- |
| MODE      | STR  |                       | Required: Mode name. If MODE is "Hold Until" then the following parameters can be sent:                           |
| YEAR      | INT  | 4-digit year (2026)   | Required with MONTH and DAY to send a date. Not a two-digit year.                                                 |
| MONTH     | INT  | 1-12                  | Required with YEAR and DAY to send a date.                                                                        |
| DAY       | INT  | 1-31                  | Required with YEAR and MONTH to send a date.                                                                      |
| HOUR      | INT  | 0-23                  | Time of the hold. Used with or without a date.                                                                    |
| MINUTE    | INT  | 0-59                  | Time of the hold. Used with or without a date.                                                                    |
| SECOND    | INT  | 0-59                  | Optional. Time of the hold.                                                                                       |

When MODE is "Hold Until" the proxy sets the hold-until time as follows:

- If YEAR, MONTH and DAY are all sent, the hold-until is that date and time.
- If no date is sent but HOUR is sent, the hold-until is the next occurrence of that time. If the time has already passed today it is tomorrow.
- If neither a date nor HOUR is sent, the previous hold-until is kept.

Sending "Hold Until" again while already in "Hold Until" updates the hold-until time.


### Lua example

```lua
local Params = {
    MODE = "Hold Until",
    YEAR = "2026",
    MONTH = "12",
    DAY = "24",
    HOUR = "18",
    MINUTE = "30",
    SECOND = "0"
}

C4:SendToProxy(bindingID, "HOLD_MODE_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("HOLD_MODE_CHANGED", Params, BindingID)
```


### Returns

`None`



[1]:	https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-proxy-variables
[2]:	https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-proxy-variables
[3]:	https://snap-one.github.io/docs-driverworks-proxyprotocol/#thermostat-proxy-variables
