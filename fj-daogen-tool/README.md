# Fugerit Mars DAO Generation (fj-daogen)

## Daogen Tool (fj-daogen-tool)

[back to fj-daogen index](../README.md)  

[![Maven Central](https://img.shields.io/maven-central/v/org.fugerit.java/fj-daogen-tool.svg)](https://mvnrepository.com/artifact/org.fugerit.java/fj-daogen-tool)
[![javadoc](https://javadoc.io/badge2/org.fugerit.java/fj-daogen-tool/javadoc.svg)](https://javadoc.io/doc/org.fugerit.java/fj-daogen-tool)

*Description* :  
Command-line tool wrapper for the [DAO Configuration dump](../src/docs/dao_dump.md), [DAO Generation](../src/docs/dao_gen.md), and `compare` features (`org.fugerit.java.daogen.base.tool.DaoGenToolHandler`).

*Status* :  
All basic features are implemented.

*Since* : fj-daogen 1.0.0
  
*Quickstart* : 

### Build the project

`mvn clean install -P singlepackage`

### For [DAO Configuration dump](../src/docs/dao_dump.md)

`java -jar target/dist-fj-daogen-tool-X.X.X.jar --action dump --db-config [database connection config] --daogen-config [path-to-output-file]`

Optional parameter: `--table-list [comma-separated table list]` (defaults to all tables).

For a sample `db-config` file see [db-config-sample.properties](src/test/resources/db-config-sample.properties).

### For [DAO Generation](../src/docs/dao_gen.md)

`java -jar target/dist-fj-daogen-tool-X.X.X.jar --action daogen --daogen-config [path-to-input-file]`  

See a [sample daogen-config.xml](src/test/resources/fugerit-daogen-config-sample.xml).

### For Compare (`--action compare`)

Supported by `DaoGenToolHandler` via `CompareHandler` to compare generated helper files against original sources.

> **Note:** `CompareHandler` currently has known argument bugs (`ARG_FOLDER2` is aliased to `"folder1"` and `ARG_TRY_DELETE_EQUAL` is spelled `"try-delere-equal"`), so treat this action as experimental until fixed in code.
