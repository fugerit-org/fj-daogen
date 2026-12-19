[Config Home](config.md) | [Docs Home](../index.md)

### &lt;entity/&gt; reference <a name="top"/>

Reference for the `entity` element and its attributes, aligned with [daogen-config-1-0.xsd](../../../fj-daogen-base/src/main/resources/config/daogen-config-1-0.xsd) (`1.0.0-rc.11`).

| Attribute | Required | Default | Example / Values | Description |
| --- | --- | --- | --- | --- |
| <a name="id"></a>`id` | Yes | — | `PUBLIC.FUGERIT.USER` | ID of the entity (usually `[[${catalog}.]${schema}.]${name}`). |
| <a name="name"></a>`name` | Yes | — | `USER` | Name of the entity (database table name / base Java class name). |
| <a name="catalog"></a>`catalog` | No | — | `PUBLIC` | Catalog prefix for queries. |
| <a name="schema"></a>`schema` | No | — | `FUGERIT` | Schema prefix for queries. |
| <a name="primaryKey"></a>`primaryKey` | No | — | `ID` or `ID_ONE,ID_TWO` | Comma-separated field IDs forming the primary key. |
| <a name="comments"></a>`comments` | No | — | `Contains users data` | Comments included in generated Java code. |
| <a name="sequenceName"></a>`sequenceName` | No | [`default-sequence`](tag_daogen-config.md#default-sequence) | `SEQ_USER` | Sequence used for the entity; overrides global `default-sequence`. |
| <a name="foreignKeys"></a>`foreignKeys` | No | — | `PUBLIC.FUGERIT.USER` | Comma-separated list of referenced entity IDs. |
| <a name="facadeMode"></a>`facadeMode` | No | `complete` | `complete`, `select`, `insert`, `delete`, `update`, `none` | Comma-separated list of facade operations to generate. |
| <a name="mapToTable"></a>`mapToTable` | No | — | `USER` | Maps the entity to a different database table name. |

[top](#top)
