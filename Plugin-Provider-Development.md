## Implementing a Plugin Provider
All PluginProvider classes implement the PluginProvider interface:

    public interface PluginProvider {
    
        List<ClassGeneratorPlugin> pluginClassGenerators();
    
        List<TypeNamePlugin> typeNamePlugins();
    }

An implmentation of the above can look like the following:

    public class DefaultPluginProvider implements PluginProvider {
    
        @Override
        public List<ClassGeneratorPlugin> pluginClassGenerators() {
            return asList(
                    new SerializablePlugin(),
                    new FieldAndMethodPlugin());
        }
    
        @Override
        public List<TypeNamePlugin> typeNamePlugins() {
            return asList(
                    new OptionalTypeNamePlugin(),
                    new UuidTypeNamePlugin(),
                    new ZonedDateTimeTypeNamePlugin());
        }
    }
