## Overview
The PluginProvider class provides lists of plugins to the Java POJO Generator that either add extra fields and methods to a Java Poet TypeSpec (ClassGeneratorPlugin) or provide a Java Poet TypeName for a given Definition (TypeNamePlugin).

## Usage in Maven Plugin
The PluginProvider class that is used by the POJO Generator can be defined by adding generatorProperties with a pojo-plugin-provider set, to the Maven Plugin setup inside the configuration, for example:

    <configuration>
        ...
        <generatorProperties>
            <pojo-plugin-provider>uk.gov.justice.generation.pojo.generators.plugin.DefaultPluginProvider</pojo-plugin-provider>
        </generatorProperties>
        ...
    </configuration>

## Provided PluginProviders
* [[DefaultPluginProvider|DefaultPluginProvider]] - The default provider used if no provider set.

## Provided ClassGeneratorPlugins
* [[BuilderPlugin|BuilderPlugin]] - Adds a Builder class and methods to each generated Java Class.
* [[EventAnnotationPlugin|EventAnnotationPlugin]] - Add Microserve Framework Event annotations to each root Java Class.
* [[FieldAndMethodPlugin|FieldAndMethodPlugin]] - Default generation of fields and methods of each Java Class.
* [[SerializablePlugin|SerializablePlugin]] - Make each Class serializable.

## Provided TypeNamePlugins
* [[OptionalTypeNamePlugin|OptionalTypeNamePlugin]] - Non required fields use Optional Java Class type.
* [[UuidTypeNamePlugin|UuidTypeNamePlugin]] - Use the UUID class for Reference Schema
* [[ZonedDateTimeTypeNamePlugin|ZonedDateTimeTypeNamePlugin]] - Use the ZonedDateTime class for Reference Schema
