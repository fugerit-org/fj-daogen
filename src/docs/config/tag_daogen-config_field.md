[Config Home](config.md) | [Docs Home](../index.md)

### &lt;field/&gt; reference <a name="top"/>

Reference for the `field` element and its attributes, aligned with [daogen-config-1-0.xsd](../../../fj-daogen-base/src/main/resources/config/daogen-config-1-0.xsd) (`1.0.0-rc.11`).

| Attribute | Required | Default | Example / Values | Description |
| --- | --- | --- | --- | --- |
| <a name="id"></a>`id` | No | — | `USERNAME` | ID of the field (base name for getters/setters). |
| <a name="comments"></a>`comments` | No | — | `User chosen name` | Comment for the field. |
| <a name="nullable"></a>`nullable` | No | `yes` | `yes` \| `no` | `'yes'` if nullable, `'no'` otherwise. |
| <a name="size"></a>`size` | No | — | `128` | Size of the field (e.g., `VARCHAR` length). |
| <a name="sqlType"></a>`sqlType` | No | — | `12` | SQL type code as defined in `java.sql.Types`. |
| <a name="sqlTypeName"></a>`sqlTypeName` | No | — | `VARCHAR` | SQL type name as returned from JDBC metadata. |
| <a name="javaType"></a>`javaType` | No | — | `java.lang.String` | Java type to use for the field. |
| <a name="udt"></a>`udt` | No | `true` | `true` \| `false` | Whether the field is included in user-defined type (`struct`) mapping. |
| <a name="structType"></a>`structType` | No | — | `some.package.UtUsername` | Overrides the default Java type in user-defined type (`struct`) mapping. |
| <a name="virtual"></a>`virtual` | No | `false` | `true` \| `false` | Virtual fields are included in the model, but excluded from persistence (CRUD) operations. |
| <a name="openapiExample"></a>`openapiExample` | No | — | `1` | OpenAPI example value (used by generators such as `MicroProfileSchemaWrapperGenerator`). |
| <a name="openapiEnumeration"></a>`openapiEnumeration` | No | — | `0,1` | Comma-separated OpenAPI enumeration values (escape literal commas as `{,}`). |
| <a name="openapiFormat"></a>`openapiFormat` | No | — | `int32` | OpenAPI format value. |
| <a name="databaseField"></a>`databaseField` | No | `false` | `FIELD_ONE` | Actual database column name when different from `id` (XSD declares `default="false"`, while its annotation notes defaulting to `id` when unset). |

[top](#top)
