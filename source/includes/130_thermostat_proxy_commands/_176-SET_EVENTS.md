## SET_EVENTS

Used in conjunction with Preset Scheduling. This command is sent to the protocol driver for updating all of the preset events. 

### Name

`SET_EVENTS ()`




| Parameter | Type   | Description                                       |
| --------- | ------ | ------------------------------------------------- |
| XML       | STRING | XML of all of the current preset scheduler events |

### Command Sent to Protocol Driver

`SET_EVENTS`

The proxy sends it whenever an event is added, modified or deleted, when a preset that has events is renamed or deleted, and again when the driver connects (when `can_preset_schedule` is true).

#### Sample XML

```xml
<events>
    <event preset_id="1" preset="Home" weekday="1" hour="6" minute="30"/>
    <event preset_id="2" preset="Away" weekday="1" hour="8" minute="0"/>
</events>
```


### Notification

No notifications returned with this command.