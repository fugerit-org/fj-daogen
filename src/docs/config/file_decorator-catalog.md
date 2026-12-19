[Config Home](config.md) | [Docs Home](../index.md)

### File : Decorator Catalog <a name="top"/>

This is the reference for the [decorator-catalog](tag_daogen-config.md#decorator-catalog) attribute in [`<daogen-config/>`](tag_daogen-config.md).

Default catalog file: [default-decorator-catalog.xml](../../../fj-daogen-base/src/main/resources/config/default-decorator-catalog.xml)

Decorators attach additional behavior or metadata to a generator identified by `<factory id="...">`.

| Target Generator (`factory id`) | Decorator ID | Class | Check Property (`info`) |
| --- | --- | --- | --- |
| `ModelGenerator` | `FugeritImplModelHelperDecorator` | `org.fugerit.java.daogen.base.gen.decorator.DefineImplModelHelperDecorator` | `package-model` |
