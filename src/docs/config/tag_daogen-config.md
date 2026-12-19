[Config Home](config.md) | [Docs Home](../index.md)

### &lt;daogen-config/&gt; reference <a name="top"/>

Reference for the `daogen-config` root element and its attributes, aligned with [daogen-config-1-0.xsd](../../../fj-daogen-base/src/main/resources/config/daogen-config-1-0.xsd) (`1.0.0-rc.11`).

| Attribute | Required | Default | Description |
| --- | --- | --- | --- |
| <a name="base-src-folder"></a>`base-src-folder` | No | `.` | Base source folder for generating code (e.g., `${project.basedir}`). |
| <a name="database-type"></a>`database-type` | No | — | Database product used (e.g., `oracle`, `postgres`, `mysql`, `db2`). |
| <a name="gen-version"></a>`gen-version` | No | — | Version written in generated code comments/javadoc. |
| <a name="gen-author"></a>`gen-author` | No | — | Author written in generated code comments/javadoc. |
| <a name="src-main-java"></a>`src-main-java` | Yes | — | Relative path to `base-src-folder` for main Java sources (e.g., `src/main/java`). |
| <a name="src-test-java"></a>`src-test-java` | No | — | Relative path to `base-src-folder` for test Java sources (e.g., `src/test/java`). |
| <a name="src-main-resources"></a>`src-main-resources` | Yes | — | Relative path to `base-src-folder` for main resources (e.g., `src/main/resources`). |
| <a name="src-test-resources"></a>`src-test-resources` | No | — | Relative path to `base-src-folder` for test resources (e.g., `src/test/resources`). |
| <a name="src-doc-openapi"></a>`src-doc-openapi` | No | — | Relative path for OpenAPI YAML helper definitions (e.g., `src/main/doc/openapi_rest`). |
| <a name="relations-last"></a>`relations-last` | No | `false` | Set to `true` if entities should be generated after relations. |
| <a name="src-helpers"></a>`src-helpers` | No | `SRC-MAIN-JAVA` | Folder mode/path for helper classes (enables `*_helper` catalogs when set; see [Generator Catalog](file_generator-catalog.md)). |
| <a name="src-mvn-generated-sources"></a>`src-mvn-generated-sources` | No | — | Relative directory for Maven-generated helper sources (used by `fj-daogen-maven-plugin`). |
| <a name="class-config"></a>`class-config` | No | `cl://config/daogen_default_class_config.xml` | Class mapping configuration for DaoGen classes. |
| <a name="type-mapper"></a>`type-mapper` | No | `org.fugerit.java.daogen.base.config.DaogenTypeMapper` | Java-to-SQL `TypeMapper` class name. |
| <a name="type-map-config"></a>`type-map-config` | No | `cl://config/daogen_default_type_mapping.xml` | Type mapping configuration file. |
| <a name="generator-catalog"></a>`generator-catalog` | No | `cl://config/default-generator-catalog.xml` | Generator catalog path (see [Generator Catalog](file_generator-catalog.md) and [config path](config_path.md)). |
| <a name="decorator-catalog"></a>`decorator-catalog` | No | `cl://config/default-decorator-catalog.xml` | Decorator catalog path (see [Decorator Catalog](file_decorator-catalog.md) and [config path](config_path.md)). |
| <a name="default-column-time-insert"></a>`default-column-time-insert` | No | — | Default column name for entity creation time (e.g., `DATE_INSERT`). |
| <a name="default-column-time-update"></a>`default-column-time-update` | No | — | Default column name for entity last update time (e.g., `DATE_UPDATE`). |
| <a name="struct-prefix"></a>`struct-prefix` | No | `OBJ_` | Prefix for database `java.sql.Struct` user type classes (common alternative: `UT_`). |
| <a name="package-model"></a>`package-model` | No | — | Package for generated model interfaces. |
| <a name="package-helper"></a>`package-helper` | No | — | Package for basic model implementation (`Helper`) and `Wrapper` classes. |
| <a name="package-helper-microprofile"></a>`package-helper-microprofile` | No | — | Package for MicroProfile OpenAPI schema wrapper classes. |
| <a name="disable-singleton"></a>`disable-singleton` | No | `disabled` | `enabled` \| `disabled`. Controls singleton generation (e.g., `RSE.DEFAULT` field). |
| <a name="dao-helper-ng-mode"></a>`dao-helper-ng-mode` | No | `disabled` | `enabled` \| `disabled`. Selects `dao.helper.ng` property set (Helper entities will not be `Serializable`). |
| <a name="dao-wrapper-ng-mode"></a>`dao-wrapper-ng-mode` | No | `disabled` | `enabled` \| `disabled`. Selects `dao.wrapper.ng` property set (Wrapper entities will not be `Serializable`). |
| <a name="dao-finder-ng-mode"></a>`dao-finder-ng-mode` | No | `disabled` | `enabled` \| `disabled`. Selects `dao.finder.ng` property set (Finder entities will not be `Serializable`). |
| <a name="dao-rest-ng-mode"></a>`dao-rest-ng-mode` | No | `disabled` | `enabled` \| `disabled`. Selects `dao.rest.ng` property set (REST entities will not be `Serializable`). |
| <a name="type-mapper-time-ng"></a>`type-mapper-time-ng` | No | `disabled` | `enabled` \| `disabled`. Uses `java.time.LocalDate`/`LocalTime`/`LocalDateTime` by default in model. |
| <a name="package-struct"></a>`package-struct` | No | — | Package for `java.sql.Struct` mapping classes. |
| <a name="package-rse"></a>`package-rse` | No | — | Package for `RSExtractor` classes. |
| <a name="package-facade-def"></a>`package-facade-def` | No | — | Package for DAO facade interfaces and finders. |
| <a name="package-facade-data-impl"></a>`package-facade-data-impl` | No | — | Package for DAO facade data implementations. |
| <a name="factory-def"></a>`factory-def` | No | — | Fully qualified name for DAO factory interface. |
| <a name="factory-data-impl"></a>`factory-data-impl` | No | — | Fully qualified name for DAO factory implementation. |
| <a name="package-rest-load"></a>`package-rest-load` | No | — | Package for JAX-RS REST load service stubs. |
| <a name="package-spring-rest-load"></a>`package-spring-rest-load` | No | — | Package for Spring REST load service stubs. |
| <a name="package-junit4-model"></a>`package-junit4-model` | No | — | Package for JUnit 4 model test stubs. |
| <a name="package-junit5-model"></a>`package-junit5-model` | No | — | Package for JUnit 5 model test stubs. |
| <a name="graalvm-reflect-config"></a>`graalvm-reflect-config` | No | — | Path (relative to `src-main-resources`) for the generated GraalVM `reflect-config.json` file. |
| <a name="base-rest-service"></a>`base-rest-service` | No | — | Base class for generated REST services. |
| <a name="openapi_host"></a>`openapi_host` | No | — | Host URI for OpenAPI specifications (e.g., `http://localhost:9080`). |
| <a name="openapi_path"></a>`openapi_path` | No | — | Base path for OpenAPI specifications. |
| <a name="default-sequence"></a>`default-sequence` | No | — | Default sequence name for entities (can be overridden per entity via `sequenceName`). |
| <a name="check-empty-interface"></a>`check-empty-interface` | No | `0` | If set to `1`, checks for empty interfaces (note: currently ignored per XSD). |
| <a name="jdk-target-version"></a>`jdk-target-version` | No | `8` | Target JDK version: `8`, `11`, `17`, `21`. |
| <a name="jee-target-mode"></a>`jee-target-mode` | No | `javax` | Target enterprise edition namespace: `javax` or `jakarta`. |
| <a name="use-statement-helper"></a>`use-statement-helper` | No | — | Fully qualified name of a `BiFunction<PreparedStatement, DAOContext, PreparedStatement>` for custom `PreparedStatement` setup (e.g., `setQueryTimeout()`). |

[top](#top)
