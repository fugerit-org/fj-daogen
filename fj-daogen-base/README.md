# Fugerit Mars DAO Generation (fj-daogen)

## Daogen Base (fj-daogen-base)

[back to fj-daogen index](../README.md)  

[![Maven Central](https://img.shields.io/maven-central/v/org.fugerit.java/fj-daogen-base.svg)](https://mvnrepository.com/artifact/org.fugerit.java/fj-daogen-base)
[![javadoc](https://javadoc.io/badge2/org.fugerit.java/fj-daogen-base/javadoc.svg)](https://javadoc.io/doc/org.fugerit.java/fj-daogen-base)

*Description* :  
Core module providing the two main features of `fj-daogen`:
- [DAO Configuration dump](../src/docs/dao_dump.md) (`DaogenConfigDump`)
- [DAO Generation](../src/docs/dao_gen.md) (`DaogenFacade`)

It also ships the default XSD schema ([daogen-config-1-0.xsd](src/main/resources/config/daogen-config-1-0.xsd)), default [generator catalog](src/main/resources/config/default-generator-catalog.xml), and default [decorator catalog](src/main/resources/config/default-decorator-catalog.xml).

*Status* :  
All basic features are implemented.

*Documentation* :  
See [configuration reference](../src/docs/config/config.md).
