## UPDATE_SCHEDULE_ENTRIES

Updates one schedule entry. This command is **NOT** handled by the proxy and must be implemented in the protocol driver. The proxy sends it when an older (V1) schedule `SET_SCHEDULE` command changes a schedule entry. New drivers use `UPDATE_SCHEDULE_ENTRY_ENABLED_FLAG` and `UPDATE_SCHEDULE_ENTRY_NAME`.


### Name

`UPDATE_SCHEDULE_ENTRIES ()`


| Parameter | Type | Description                                         |
| --------- | ---- | --------------------------------------------------- |
| ENTRIES   | XML  | A `<ScheduleUpdate>` element holding one update.    |

#### Sample ENTRIES XML

```xml
<ScheduleUpdate>
    <ScheduleEntryUpdate DayOfWeek="1" EntryIndex="2" EntryTime="1080" IsEnabled="true" HeatSetpoint="2940" CoolSetpoint="2990"/>
</ScheduleUpdate>
```

| Attribute      | Description                                                                                                     |
| -------------- | --------------------------------------------------------------------------------------------------------------- |
| `DayOfWeek`    | Day of the week, 0-6, with Sunday = 0.                                                                          |
| `EntryIndex`   | Entry index within the day.                                                                                     |
| `EntryTime`    | Start time in minutes after midnight (hour x 60 + minute).                                                      |
| `IsEnabled`    | Whether the entry is enabled.                                                                                   |
| `HeatSetpoint` | Heat setpoint, converted from the thermostat's current scale to the proxy's temperature units (not degrees).    |
| `CoolSetpoint` | Cool setpoint, converted the same way.                                                                          |

The values in the sample are only an illustration of the format.


### Command Sent to Protocol Driver

`UPDATE_SCHEDULE_ENTRIES`


### Returns

`None`
