## DR\_EVENT

Used to inform the proxy of the state of a demand response (DR) event. Changes the variables `IN_DR_EVENT` (ID = 1114), `CUR_DR_SETPOINT` (ID = 1115), `CUR_DR_ENDTIME` (ID = 1116) and `DR_EVENT_IS_MANDATORY` (ID = 1123). The event state is sent to the UI as `in_drlc_event`.


### Name

`DR_EVENT ()`


| Parameter      | Type | Description                                           |
| -------------- | ---- | ----------------------------------------------------- |
| IN_EVENT       | BOOL | Required. If a DR event is active.                    |
| EVENT_SETPOINT | INT  | Required. The setpoint of the event (read as integer).|
| END_TIME       | INT  | Required. The end time of the event (read as integer).|
| IS_MANDATORY   | BOOL | Required. If the event is mandatory.                  |


### Lua example

```lua
local Params = {
    IN_EVENT = tostring(true),
    EVENT_SETPOINT = tostring(78),
    END_TIME = tostring(os.time() + 3600),
    IS_MANDATORY = tostring(false)
}

C4:SendToProxy(bindingID, "DR_EVENT", Params, "NOTIFY")

-- if using the template code you can use SendNotify
--SendNotify("DR_EVENT", Params, BindingID)
```


### Returns

`None`
