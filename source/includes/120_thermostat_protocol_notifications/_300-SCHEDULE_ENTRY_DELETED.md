## SCHEDULE_ENTRY_DELETED

Notification that should be sent to the proxy when a schedule entry is deleted.


### Name

`SCHEDULE_ENTRY_DELETED` This notification is new in 4.3.0.

### Parameters

|Name|Type|Description|
|---|---|---|
|`ENTRY_INDEX`|INTEGER|Required. The schedule entry index to delete.|
|`DAY_INDEX`|INTEGER|Optional. The day index to target. If omitted, the delete is applied across all days.|

### Updated variables

- `EntireSchedule` (ID = 1113), only when `DAY_INDEX` is omitted (all days)

### Lua example

```lua
local Params = {
    ENTRY_INDEX = "2",
    DAY_INDEX = "0"
}

C4:SendToProxy(bindingID, "SCHEDULE_ENTRY_DELETED", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("SCHEDULE_ENTRY_DELETED", Params, BindingID)
```


### Returns

None.

This notification is new in 4.3.0. If a specific `DAY_INDEX` is provided, the handler deletes that one schedule entry for that day; otherwise, it applies the delete across all days. After the update, it sends the affected entry (one day) or the whole schedule (all days) to the UI. Only the all-days path updates `EntireSchedule`.