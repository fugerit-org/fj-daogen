[Docs Home](index.md)

## DAO Configuration dump

This feature creates a stub `daogen-config.xml` file from an existing relational database schema using the JDBC Metadata API. The generated file can then be refined and used as input for [DAO Generation](dao_gen.md).

### CLI Usage (`fj-daogen-tool`)

Build the shaded tool jar:

```bash
mvn clean install -P singlepackage
```

Run the dump action:

```bash
java -jar target/dist-fj-daogen-tool-X.X.X.jar \
  --action dump \
  --db-config path/to/db-config.properties \
  --daogen-config path/to/output-daogen-config.xml
```

Parameters (from `org.fugerit.java.daogen.base.tool.DaoGenToolHandler`):
* `--action dump` (required)
* `--db-config` (required) — path to a properties file with JDBC connection parameters (see [db-config-sample.properties](../../fj-daogen-tool/src/test/resources/db-config-sample.properties))
* `--daogen-config` (required) — output file path for the generated XML configuration
* `--table-list` (optional) — comma-separated list of table names to dump (defaults to all tables)

### Programmatic Usage (`fj-daogen-base`)

The dump API is exposed through `org.fugerit.java.daogen.base.config.DaogenConfigDump.dumpConfig(cf, params, writer, tableNameList)`.

> **Note:** The Maven plugin `dump` goal (`daogen:dump`) is currently a stub and does not perform a database dump. Use `fj-daogen-tool` or `DaogenConfigDump` directly instead.
