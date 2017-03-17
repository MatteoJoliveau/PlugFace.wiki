PlugFace was made from the ground up to be simple and versatile. It does not restrict to a single usecase and provides developers with a simple yet flexible interface.  
There are basically two side in a PlugFace-enabled software: the application and the plugins.

With *application* we mean a piece of software that wants to extend its functionality by delegating actions to plugins.
With *plugin* we mean a subapplication that implements the `Plugin` interface in one of its classes and perform some duties under the control of an application.

## Application 
#### Plugin Manager
   The core of the application side is the [Plugin Manager](https://github.com/MatteoJoliveau/PlugFace/wiki/Plugin-Manager).
It handles all the plugin orchestration and management, from loading plugin jars to executin extension methods.  
It should be the primary way for an application to manage the plugin echosystem.
From 0.3.0 there are three types of PluginManagers.  
* The plain `PluginManager` interface, which defines the public API common to all managers.  
* An `AbstractPluginManager` class, which is an abstract implementation of the main interface that delegates to its subclasses the implementation of the plugin loading logic.
* A concrete `DefaultPluginManager`, the recommended class to use, that extends `AbstractPluginManager` and implements a default loading logic.

#### PlugFace Context
   The [PlugFace Context](https://github.com/MatteoJoliveau/PlugFace/wiki/PlugFace-Context) is the application's plugin repository. When a plugin is loaded, its classes are added to the JVM but not registered into the context. This means that the Plugin object is not accessible outside of the class that performed the loading. 

A `PlugfaceContext` holds a reference to all the registered Plugins and all the instantiated managers (which require a context to be passed to the manager constructor, so they are registered by default). It is basically a glorified HashMap that holds two sets of entries, one based on a name-plugin pair and the other based on a name-manager pair. 
A plugin can be retrieved from the context through its name, which has hopefully been defined by the plugin developer.    
The plugin name is also used to execute extension methods, since it is required to retrieve the target plugin from the context.

From 0.3.0, the `PluginManager` supports both autoregistering plugin loading and non-autoregistering plugin loading.
When loading plugins, if `loadPlugins(boolean autoregister)` is set to `true` the plugins will automatically be registered into the context of the manager that performs the loading.

#### Sandbox and Plugin Permissions
**Don't Trust the Plugins**. This is the golden rule of PlugFace. When you import somebody else's code into your application, bad things can happen. A malicious developer can put dangerous code into his plugin and let it run into your application, stealing datas and breaking things.  
This is why PlugFace let plugins run in isolated sandboxes, withouth any permission granted. Plugins can then do their stuff as much as they want, as long as they stay inside the JVM. Trying to perform extra tasks will result in a `SecurityException` being thrown.

But plugins can have good reasons for wanting to do stuff that are secured. Accessing files or the network can be useful for plugins that for instance produce reports and send them to some remote storage, or log to file.  
PlugFace expose a permission system based around a simple properties object. A `PluginManager` can use [`setProperties()`](http://plugface.org/apidocs/org/plugface/PluginManager.html#setPermissions-java.util.Properties-)

Let's imagine that we have a plugin called *reportPlugin*, packaged in a *report-plugin-1.0.jar* file, that needs to access a directory `/home/user/reports` to read and write logs.
In our *permissions.properties* file, that we have passed to the PluginManager, let's define a property:

```properties
permissions.report-plugin-1.0.files=read /home/user/reports, write /home/user/reports
```

The syntax is very simple: 
`permissions.pluginJarFileNameWithoutFileExtension.nameOfThePermissions= permission1, permission2, permission3...`  
Every entry defines a single permission for a single plugin. Every plugin needs its entries and every permission type for a plugin needs its entries.  
The permissions are standard [Java Permissions](http://docs.oracle.com/javase/7/docs/technotes/guides/security/permissions.html), as of 0.3.0 there are 4 permissions supported: 
* [File Permissions](http://docs.oracle.com/javase/7/docs/technotes/guides/security/permissions.html#FilePermission) (`permissions.pluginName.files`)
* [Net Permissions](http://docs.oracle.com/javase/7/docs/technotes/guides/security/permissions.html#NetPermission) (`permissions.pluginName.network`)
* [Security Permissions](http://docs.oracle.com/javase/7/docs/technotes/guides/security/permissions.html#SecurityPermission) (`permissions.pluginName.policyManagement`) ***WILL BE RENAMED TO `permissions.pluginName.security` IN FUTURE VERSIONS***
* [Runtime Permissions](http://docs.oracle.com/javase/7/docs/technotes/guides/security/permissions.html#RuntimePermission) (`permissions.pluginName.runtime`)  

Support for more permissions is planned for future releases.

#### Extensions
Many applications needs their plugins to do more than just run on their own. They may need them to implement a particular API to execute specific tasks, but distributing an application SDK is not always something practical.  
Plugin developers already have to depend on PlugFace, having another dependency is a useless burden in terms of size and complexity.

Yet, we need a way for application to invoke specific methods on plugins. In PlugFace world, this is called ***loosely coupled API with automatic method discovery***. Which is just a fancy way to say “Java reflection and annotations mixed together”. 

PlugFace defines a practical `@ExtensionMethod` annotation that can be used in the `Plugin` class to mark methods required by specific applications. The `PluginManager` will automagically discover those methods when the plugin is loaded and will cache them for later uses. The methods can be executed by calling `execExtension()` from the manager. See [Extensions](https://github.com/MatteoJoliveau/PlugFace/wiki/Extensions) for more information on how PlugFace extensions work.
***
## Plugin  
#### Plugin Interface   
The mother of all plugins, the `Plugin` interface is the base API specification for PlugFace's plugins. It defines the necessary methods that all plugins should implement, from utility methods such as `getName()` or `setPluginConfiguration()` to the management methods such as `start()`, `stop()` and `execute()`.  

Since 0.3.0, when the `execute()` method was introduced, `Plugin` has generics and can define the Input and Output types for the `execute()` method.  
For example, a plugin that can accept a file and output a String will have a method called `public String execute(File file)`, and will implement `Plugin<File, String>`.

#### DefaultPlugin
The base abstract class for plugins, extending `DefaultPlugin` will give you all the utility methods implementations, living up to you only to implement your plugin logic in `start()`, `stop()` and `execute()`.

#### SimplePlugin 
This abstract class is an alternative to `DefaultPlugin` for plugins that don't need the `execute()` method. It does not need generics in its signature and every attempt to call `execute()` on a `SimplePlugin` will result in a `UnsupportedOperationException` being thrown.