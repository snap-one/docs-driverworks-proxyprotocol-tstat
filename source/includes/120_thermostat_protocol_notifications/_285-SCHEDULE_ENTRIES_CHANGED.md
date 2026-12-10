## SCHEDULE\_ENTRIES\_CHANGED

Notification that should be sent to the proxy when several schedule entries have changed at once. The proxy updates each entry in the XML, then sends the whole schedule to the UI.

If the proxy has no schedule, the notification is ignored.


### Name

`SCHEDULE_ENTRIES_CHANGED ()`


| Parameter | Type | Description                                                                                          |
| --------- | ---- | ---------------------------------------------------------------------------------------------------- |
| ENTRIES   | XML  | Required. XML text string containing one `ScheduleEntryUpdate` element for each entry that changed. |

Each `ScheduleEntryUpdate` element carries its values as attributes:

| Attribute     | Type | Description                                                                                       |
| ------------- | ---- | ------------------------------------------------------------------------------------------------- |
| DayIndex      | NUM  | Day of week: 0 = Sunday, 1 = Monday. `DayOfWeek` is also accepted.                                |
| EntryIndex    | NUM  | Entry number for that day. 0 = the first entry.                                                   |
| TimeMinute    | NUM  | Minutes past midnight. `EntryTime` is also accepted.                                              |
| EnabledFlag   | BOOL | If the entry is enabled. `IsEnabled` is also accepted.                                            |
| HeatSetpoint  | NUM  | Heat setpoint, read as an integer.                                                                |
| CoolSetpoint  | NUM  | Cool setpoint, read as an integer.                                                                |
| EntryName     | STR  | Optional. Name of the entry.                                                                      |
| CanChangeName | BOOL | Optional. If the entry name can be changed.                                                       |
| CanDelete     | BOOL | Optional. If the entry can be deleted.                                                            |

An entry with a day or entry index out of range is skipped.


### Lua example

```lua
local Entries = [[<ScheduleEntryUpdates>
    <ScheduleEntryUpdate DayIndex="1" EntryIndex="0" TimeMinute="360" EnabledFlag="true" HeatSetpoint="70" CoolSetpoint="76"/>
    <ScheduleEntryUpdate DayIndex="1" EntryIndex="1" TimeMinute="1080" EnabledFlag="true" HeatSetpoint="68" CoolSetpoint="74"/>
</ScheduleEntryUpdates>]]

local Params = {
    ENTRIES = Entries
}

C4:SendToProxy(bindingID, "SCHEDULE_ENTRIES_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("SCHEDULE_ENTRIES_CHANGED", Params, BindingID)
```


### Returns

`None`
