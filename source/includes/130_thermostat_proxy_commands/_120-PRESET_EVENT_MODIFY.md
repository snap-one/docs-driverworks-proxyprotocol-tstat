## PRESET\_EVENT\_MODIFY

Modifies an existing Preset Schedule Event. This command is only valid when the protocol driver supports the `can_preset_schedule` capability. Preset schedule events are not available with `can_fixed_schedule_and_presets`: Composer does not show them while it is true.


### Name

`PRESET_EVENT_MODIFY ()`


| Parameter                | Type | Description                                                                                             |
| ------------------------ | ---- | ------------------------------------------------------------------------------------------------------- |
| PRESET                   | STR  | Preset name                                                                                             |
| PRESET_ID (new to 4.3.0) | INT  | Preset ID. Added in 4.3.0. Preferred over PRESET when both are present. Mutually exclusive with PRESET. |
| WEEKDAY                  | INT  | Day of the week. Valid range is 0-6, with Sunday = 0.                                                   |
| HOUR                     | INT  | 0-23                                                                                                    |
| MINUTE                   | INT  | 0-59                                                                                                    |
| NEW_WEEKDAY              | INT  | New day of the week. Valid range is 0-6, with Sunday = 0                                                |
| NEW_HOUR                 | INT  | New hour of the day. Valid range is 0-23.                                                               |
| NEW_MINUTE               | INT  | New minute of the hour. Valid range is 0-59.                                                            |


### Returns

`None`


### Command Sent to Protocol Driver

`SET_PRESETS` — sends the current preset XML payload to the protocol driver.


### Usage Note

Modifying an event to the same time as a different preset event will result in the different preset event being deleted and the new one being put in at that time.


