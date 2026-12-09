## SCHEDULE\_ENTRY\_CHANGED

Notification that should be sent to the proxy when a change is made to the HVAC schedules. Every entry that is changed will send one protocol notification.

If the entry had been deleted, it is restored first. Only the parameters that are sent are applied to the entry.

 
### Name

`SCHEDULE_ENTRY_CHANGED ()` 


| Parameter     | Type | Description                                                                                                         |
| ------------- | ---- | ------------------------------------------------------------------------------------------------------------------- |
| DayIndex      | NUM  | Required. Number representing day of week: 0= Sunday, 1=Monday                                                     |
| EntryIndex    | NUM  | Required. 0 to the number of entries the day can support. 0 = the first entry, 1 = the second entry.                |
| TimeMinutes   | NUM  | Optional. Number of minutes past midnight for the entry change.  For example 360= 6:00AM.                           |
| EnabledFlag   | BOOL | Optional. Enables or disables a schedule. By default, the first four schedules are enabled.                         |
| HeatSetpoint  | NUM  | Optional. Temperature designated to start the heating system. Read as an integer, so decimals are truncated.        |
| CoolSetpoint  | NUM  | Optional. Temperature designated to start the cooling system. Read as an integer, so decimals are truncated.        |
| Units         | STR  | Optional. F or C - Fahrenheit or Celsius. Applies to HeatSetpoint and CoolSetpoint. If not sent, the proxy's internal units are used. |
| EntryName     | STR  | Optional. Name of the entry. Modified in 4.3.0.                                                                     |
| CanDelete     | BOOL | Optional. If the entry can be deleted. Modified in 4.3.0.                                                           |
| CanChangeName | BOOL | Optional. If the entry name can be changed. Modified in 4.3.0.                                                      |


### Lua example

```lua
local Params = {
    DayIndex = "1",
    EntryIndex = "0",
    TimeMinutes = "360",
    EnabledFlag = "true",
    HeatSetpoint = "70",
    CoolSetpoint = "76",
    Units = "F",
    EntryName = "Wake"
}

C4:SendToProxy(bindingID, "SCHEDULE_ENTRY_CHANGED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("SCHEDULE_ENTRY_CHANGED", Params, BindingID)
```

 

### Returns

`None`
