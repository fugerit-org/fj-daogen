[Docs Home](../index.md)

## DaoGen Maven Plugin Reference

Online plugin site: [daogen:generate](https://docs.fugerit.org/data/java/site/fj-daogen-maven-plugin/generate-mojo.html) | Working example: [fj-daogen-sample/pom.xml](../../../fj-daogen-sample/pom.xml)

### Available Goals

| Goal | Mojo Class | Status | Notes |
| --- | --- | --- | --- |
| `generate` | `MojoGenerate` | Stable | Runs `DaogenFacade.generate()` with the configured XML file and optional property overrides. |
| `generate-lazy` | `MojoGenerateLazy` | Experimental | Same as `generate`, configured to skip incremental builds in Eclipse (m2e). |
| `dump` | `MojoDump` | Stub | Currently logs a placeholder message and does not perform a dump. Use `fj-daogen-tool` instead. |

### Parameters (`generate` and `generate-lazy`)

Defined in `org.fugerit.java.daogen.maven.AbstractMojoGenerate`:

| Parameter | Alias | Required | Description |
| --- | --- | --- | --- |
| `daogenConfig` | `daogen.config` | Yes | Path to `daogen-config.xml`. |
| `genBaseDir` | `base-src-folder` | Yes | Generation source base directory; overrides `base-src-folder`. |
| `generatedSourceHelper` | `src-mvn-generated-sources` | No | Relative folder for Maven-generated helper sources (e.g., `target/generated-sources/daogen`); overrides `src-mvn-generated-sources`. |
| `generatorCatalog` | `generator-catalog` | No | Overrides `generator-catalog` (e.g., `file://${project.basedir}/src/main/daogen/generator-catalog.xml`). |
| `decoratorCatalog` | `decorator-catalog` | No | Overrides `decorator-catalog` (e.g., `file://${project.basedir}/src/main/daogen/decorator-catalog.xml`). |

### Example Configuration

```xml
<properties>
	<gen.base.dir>${project.basedir}</gen.base.dir>
	<generated.source.daogen>target/generated-sources/daogen</generated.source.daogen>
</properties>

<plugin>
	<groupId>org.fugerit.java</groupId>
	<artifactId>fj-daogen-maven-plugin</artifactId>
	<version>${fj-daogen-version}</version>
	<executions>
		<execution>
			<id>daogen</id>
			<phase>generate-sources</phase>
			<goals>
				<goal>generate</goal>
			</goals>
		</execution>
	</executions>
	<configuration>
		<daogenConfig>${project.basedir}/src/main/daogen/fugerit-sample-daogen-config.xml</daogenConfig>
		<genBaseDir>${gen.base.dir}</genBaseDir>
		<generatedSourceHelper>${generated.source.daogen}</generatedSourceHelper>
	</configuration>
</plugin>
```

> If you set `generatedSourceHelper`, add `build-helper-maven-plugin` to register `${gen.base.dir}/${generated.source.daogen}` as a source folder. See [fj-daogen-sample/pom.xml](../../../fj-daogen-sample/pom.xml) for the complete setup.
