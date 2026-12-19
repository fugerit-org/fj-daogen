[Docs Home](index.md)

## DAO Generation

The main feature of `fj-daogen` generates Java persistence artifacts (and optional supporting files) configured in `daogen-config.xml`.

See a complete [sample daogen-config.xml](../../fj-daogen-sample/src/main/daogen/fugerit-sample-daogen-config.xml).

### Ways to Run Generation

1. **Maven Plugin (`fj-daogen-maven-plugin`)** — recommended for Maven builds. See [Maven plugin documentation](maven-plugin/generate.md).
2. **CLI Tool (`fj-daogen-tool`)** — run standalone with:

```bash
java -jar target/dist-fj-daogen-tool-X.X.X.jar \
  --action daogen \
  --daogen-config path/to/daogen-config.xml
```

3. **Programmatic API (`fj-daogen-base`)** — call `org.fugerit.java.daogen.base.config.DaogenFacade.generate(inputStream)` (with optional `Properties` overrides).

### Next Steps

* [Configuration reference](config/config.md)
* [Generator Catalog](config/file_generator-catalog.md)
* [Decorator Catalog](config/file_decorator-catalog.md)
