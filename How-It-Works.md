PlugFace was made from the ground up to be simple and versatile. It does not restrict to a single usecase and provides developers with a simple yet flexible interface.  
There are basically two side in a PlugFace-enabled software: the application and the plugins.

With *application* we mean a piece of software that wants to extend its functionality by delegating actions to plugins.
With *plugin* we mean a subapplication that implements the `Plugin` interface in one of its classes and perform some duties under the control of an application.

## Application 
#### Plugin Manager
   The core of the application side is the [Plugin Manager](https://github.com/MatteoJoliveau/PlugFace/wiki/Plugin-Manager).
It handles all the plugin orchestration and management, from loading plugin jars to executin extension methods.  
It should be the primary way for an application to manage the plugin echosystem.

#### PlugFace Context
   The [PlugFace Context](https://github.com/MatteoJoliveau/PlugFace/wiki/PlugFace-Context) is the application's plugin repository. When a plugin is loaded, its classes are added to the JVM but not registered into the context. This means that the Plugin object is not accessible outside of the class that performed the loading. 

A `PlugfaceContext` holds a reference to all the registered Plugins and all the instantiated managers (which require a context to be passed to the constructor, so they are registered by default). It is basically a glorified HashMap that holds to sets of entries, one based on a name-plugin pair and the other based on a name-manager pair. 
A plugin can be retrieved from the context through its name, which has hopefully been defined by the plugin developer and/or been modified at runtime by the application.  
The plugin name is also used to execute extension methods, since it is required to retrieve the target plugin from the context.

#### Sandbox and Plugin Permissions
TODO

#### Extensions
Many applications needs their plugins to do more than just run on their own. They may need them to implement a particular API to execute specific tasks, but distributing an application SDK is not always something practical.  
Plugin developers already have to depend on PlugFace, having another dependency is a useless burden in terms of size and complexity.

Yet, we need a way for application to invoke specific methods on plugins. In PlugFace world, this is called ***loosely coupled API with automatic method discovery***. Which is just a fancy way to say “Java reflection and annotations mixed together”. 

PlugFace defines a practical `@ExtensionMethod` annotation that can be used in the `Plugin` class to mark methods required by specific applications. The `PluginManager` will automagically discover those methods when the plugin is loaded and will cache them for later uses. The methods can be executed by calling `execExtension()` from the manager. See [Extensions](https://github.com/MatteoJoliveau/PlugFace/wiki/Extensions) for more information on how PlugFace extensions work.

## Plugin

TODO
