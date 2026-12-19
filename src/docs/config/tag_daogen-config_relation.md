[Config Home](config.md) | [Docs Home](../index.md)

### &lt;relation/&gt; reference <a name="top"/>

Reference for the `relation` element and its attributes, aligned with [daogen-config-1-0.xsd](../../../fj-daogen-base/src/main/resources/config/daogen-config-1-0.xsd) (`1.0.0-rc.11`).

| Attribute | Required | Default | Example / Values | Description |
| --- | --- | --- | --- | --- |
| <a name="id"></a>`id` | Yes | — | `userToAddress` | ID of the relation. |
| <a name="comment"></a>`comment` | No | — | — | Comment for the relation. |
| <a name="name"></a>`name` | No | — | `USER_ADDRESSES` | Name of the relation (used for the field name in the generated Java model). |
| <a name="from"></a>`from` | No | — | `PUBLIC.FUGERIT.USER` | ID of the entity model where the relation is added. |
| <a name="to"></a>`to` | No | — | `PUBLIC.FUGERIT.ADDRESS` | ID of the target entity type for the relation. |
| <a name="mode"></a>`mode` | No | — | `one` \| `many` | Relation cardinality (`one` or `many`). |
| <a name="key"></a>`key` | No | — | `ID_USER` | Comma-separated field IDs used for the foreign key. |

[top](#top)
