## HUMIDITY VALUE CONNECTION CLASS COMMANDS

Please see the Samples folder delivered in this SDK for Thermostat (V2) code examples.


## VALUE\_INITIALIZE
The value has been initialized. OnBindingChanged will cause this command to be sent automatically when the sending device goes Online.

### Signature

`VALUE_INITIALIZE ()`


| Parameter | Description |
| --- | --- |
| str | STATUS: Default is the status after first loading a driver and the value has never been set. `active` - Status if the value is active. `last_known` - The Last value received. The device either went offline or it has not been heard from since a reboot. |
| int | TIMESTAMP:  Timestamp of when the last value was received. |
| int | VALUE: Last known humidity. |

When the proxy's connection to its protocol driver changes, it sends only STATUS.




## VALUE\_CHANGED
The value has changed.

### Signature

`VALUE_CHANGED ()`


| Parameter | Description |
| --- | --- |
| int | VALUE |
| int | TIMESTAMP:  Timestamp of when the change occurred. |




## VALUE\_UNAVAILABLE
The value is possibly no longer accurate. OnBindingChanged, device went Offline, etc

### Signature

`VALUE_UNAVAILABLE ()`


| Parameter | Description |
| --- | --- |
| str | STATUS: offline - Device went offline or was unbound. |