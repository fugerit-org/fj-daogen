[Docs Home](../index.md)

## DaoGen configuration reference

`<daogen-config/>` structure:

```text
+--daogen-config
   +--relation(*)
   +--entity(*)
      +--field(*)
```

Reference documents:
* [daogen-config-1-0.xsd](../../../fj-daogen-base/src/main/resources/config/daogen-config-1-0.xsd) (schema version `1.0.0-rc.11`)
* [Generated XSD HTML Reference](daogen-config-xsd-ref.html)
* [daogen-config changelog](daogen-config-changelog.md)

Element references:
* [`<daogen-config/>`](tag_daogen-config.md)
* [`<entity/>`](tag_daogen-config_entity.md)
* [`<field/>`](tag_daogen-config_field.md)
* [`<relation/>`](tag_daogen-config_relation.md)

Additional configuration:
* [Generator Catalog](file_generator-catalog.md)
* [Decorator Catalog](file_decorator-catalog.md)

General information:
* [About config path](config_path.md)

Here is a complete [sample daogen-config.xml](../../../fj-daogen-sample/src/main/daogen/fugerit-sample-daogen-config.xml).
