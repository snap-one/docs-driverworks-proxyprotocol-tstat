## SET_PRESETS

Sends the full list of presets to the protocol driver. This command is **NOT** handled by the proxy and must be implemented in the protocol driver. The proxy sends it whenever a preset is added, modified, renamed or deleted, and again when the driver connects.


### Name

`SET_PRESETS ()`


| Parameter | Type | Description                                           |
| --------- | ---- | ----------------------------------------------------- |
| XML       | XML  | The `<presets>` XML for all of the current presets.   |

#### Sample XML

Each `<preset>` element has these attributes:

| Attribute       | Description                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------ |
| `preset_id`     | The preset ID.                                                                                               |
| `name`          | The preset name.                                                                                             |
| `preset_fields` | The preset's `<preset_fields>` XML, stored as an (escaped) attribute value.                                  |
| `preset_edit`   | How the preset may be edited: `all`, `name` or `read_only`.                                                  |
| `previous_name` | Only present in the first update after the preset was renamed. It holds the old name.                        |

```xml
<presets>
    <preset preset_id="1" name="Home" preset_fields="&lt;preset_fields&gt;&lt;field id=&quot;heat_setpoint_f&quot; value=&quot;70&quot;/&gt;&lt;field id=&quot;cool_setpoint_f&quot; value=&quot;75&quot;/&gt;&lt;/preset_fields&gt;" preset_edit="all"/>
    <preset preset_id="2" name="Away" preset_fields="&lt;preset_fields/&gt;" preset_edit="all" previous_name="Out"/>
</presets>
```

The unescaped `preset_fields` value looks like this:

```xml
<preset_fields>
    <field id="heat_setpoint_f" value="70"/>
    <field id="cool_setpoint_f" value="75"/>
</preset_fields>
```
