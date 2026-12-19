[Config Home](config.md) | [Docs Home](../index.md)

### File : Generator Catalog <a name="top"/>

This is the reference for the [generator-catalog](tag_daogen-config.md#generator-catalog) attribute in [`<daogen-config/>`](tag_daogen-config.md).

A generator catalog defines entity and factory generator groups:
* **Entity catalog** — generators applied to every entity (`entity_generators` or `entity_generators_helper`, both extending `entity_generators_base`).
* **Factory catalog** — generators applied once per run (`factory_generators` or `factory_generators_helper`, both extending `factory_generators_base`).

If the `daogen-config` attribute [src-helpers](tag_daogen-config.md#src-helpers) is defined, the catalog uses:
* `entity_generators_helper`
* `factory_generators_helper`

Otherwise, it uses:
* `entity_generators`
* `factory_generators`

Generally, generators in the catalog extend [DaogenBasicGenerator](../code/DaogenBasicGenerator.md).

Default catalog file: [default-generator-catalog.xml](../../../fj-daogen-base/src/main/resources/config/default-generator-catalog.xml)

#### `entity_generators_base`

| ID | Class | Check Property (`info`) | Description |
| --- | --- | --- | --- |
| `ModelGenerator` | `org.fugerit.java.daogen.base.gen.ModelGenerator` | `package-model` | Interface `Model${Entity}` |
| `HelperGenerator` | `org.fugerit.java.daogen.base.gen.HelperGenerator` | `package-helper` | Basic implementation `Helper${Entity}` |
| `WrapperGenerator` | `org.fugerit.java.daogen.base.gen.WrapperGenerator` | `package-helper` | Wrapper class `Wrapper${Entity}` |
| `MicroProfileSchemaWrapperGenerator` | `org.fugerit.java.daogen.base.gen.MicroProfileSchemaWrapperGenerator` | `package-helper-microprofile` | MicroProfile OpenAPI schema wrapper `MPSchema${Entity}` |
| `StructGenerator` | `org.fugerit.java.daogen.base.gen.StructGenerator` | `package-struct` | Database user type (struct) mapping class |
| `FinderGenerator` | `org.fugerit.java.daogen.base.gen.FinderGenerator` | `package-facade-def` | Finder class `${Entity}Finder` |
| `RSEGenerator` | `org.fugerit.java.daogen.base.gen.RSEGenerator` | `package-rse` | `ResultSet` extractor `${Entity}RSE` |
| `DocOpenAPIRestGenerator` | `org.fugerit.java.daogen.base.gen.DocOpenAPIV3RestGenerator` | `src-doc-openapi` | OpenAPI v3 YAML descriptor stub |
| `Junit4ModelGenerator` | `org.fugerit.java.daogen.base.gen.Junit4ModelGenerator` | `package-junit4-model` | JUnit 4 model test stub `${Entity}Junit4ModelTest` |
| `Junit5ModelGenerator` | `org.fugerit.java.daogen.base.gen.Junit5ModelGenerator` | `package-junit5-model` | JUnit 5 model test stub `${Entity}Junit5ModelTest` |

#### `entity_generators` (extends `entity_generators_base`)

| ID | Class | Check Property (`info`) |
| --- | --- | --- |
| `FacadeDefGenerator` | `org.fugerit.java.daogen.base.gen.FacadeDefGenerator` | `package-facade-def` |
| `FacadeImplDataGenerator` | `org.fugerit.java.daogen.base.gen.FacadeImplDataGenerator` | `package-facade-data-impl` |
| `RestLoadGenerator` | `org.fugerit.java.daogen.base.gen.RestLoadGenerator` | `package-rest-load` |

#### `entity_generators_helper` (extends `entity_generators_base`)

| ID | Class | Check Property (`info`) |
| --- | --- | --- |
| `FacadeDefHelperGenerator` | `org.fugerit.java.daogen.base.gen.helper.FacadeDefHelperGenerator` | `package-facade-def` |
| `FacadeDefRealGenerator` | `org.fugerit.java.daogen.base.gen.helper.FacadeDefRealGenerator` | `package-facade-def` |
| `FacadeImplDataHelperGenerator` | `org.fugerit.java.daogen.base.gen.helper.FacadeImplDataHelperGenerator` | `package-facade-data-impl` |
| `FacadeImplDataRealGenerator` | `org.fugerit.java.daogen.base.gen.helper.FacadeImplDataRealGenerator` | `package-facade-data-impl` |
| `RestLoadHelperGenerator` | `org.fugerit.java.daogen.base.gen.helper.RestLoadHelperGenerator` | `package-rest-load` |
| `RestLoadRealGenerator` | `org.fugerit.java.daogen.base.gen.helper.RestLoadRealGenerator` | `package-rest-load` |
| `SpringRestLoadHelperGenerator` | `org.fugerit.java.daogen.base.gen.helper.SpringBootLoadHelperGenerator` | `package-spring-rest-load` |
| `SpringRestLoadRealGenerator` | `org.fugerit.java.daogen.base.gen.helper.SpringBootLoadRealGenerator` | `package-spring-rest-load` |

#### `factory_generators_base`

| ID | Class | Check Property (`info`) |
| --- | --- | --- |
| `GraalVMReflectConfigGenerator` | `org.fugerit.java.daogen.base.gen.GraalVMReflectConfigGenerator` | `graalvm-reflect-config` |

#### `factory_generators` (extends `factory_generators_base`)

| ID | Class | Check Property (`info`) |
| --- | --- | --- |
| `FactoryDefGenerator` | `org.fugerit.java.daogen.base.gen.FactoryDefGenerator` | `factory-def` |
| `FactoryDataImplGenerator` | `org.fugerit.java.daogen.base.gen.FactoryDataImplGenerator` | `factory-data-impl` |

#### `factory_generators_helper` (extends `factory_generators_base`)

| ID | Class | Check Property (`info`) |
| --- | --- | --- |
| `FactoryDefHelperGenerator` | `org.fugerit.java.daogen.base.gen.helper.FactoryDefHelperGenerator` | `factory-def` |
| `FactoryDefRealGenerator` | `org.fugerit.java.daogen.base.gen.helper.FactoryDefRealGenerator` | `factory-def` |
| `FactoryDataImplHelperGenerator` | `org.fugerit.java.daogen.base.gen.helper.FactoryDataImplHelperGenerator` | `factory-data-impl` |
| `FactoryDataImplRealGenerator` | `org.fugerit.java.daogen.base.gen.helper.FactoryDataImplRealGenerator` | `factory-data-impl` |

[Source: `ModelGenerator.java`](../../../fj-daogen-base/src/main/java/org/fugerit/java/daogen/base/gen/ModelGenerator.java) | [Javadoc](https://javadoc.io/doc/org.fugerit.java/fj-daogen-base)
