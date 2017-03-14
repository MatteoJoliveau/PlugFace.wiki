# PlugFace Quickstart

Start using PlugFace **now**!  
It's really easy to import PlugFace in your application and start using plugins.  

**Before you start**, follow the instruction to [download](https://github.com/MatteoJoliveau/PlugFace/wiki/Download) PlugFace with the method of your choice. We reccomend downloading the latest `RELEASE` version to avoid build breaking and half implemented features.  
***WARNING*** PlugFace is **NOT** to be considered production ready until 1.0.0-RELEASE comes out.

***
### Applications Quickstart
To use PlugFace in your application you will only need three things:  

1. A `PluginManager` that will manage (duh) your interactions with the plugins;  
2. A `PlugfaceContext` to manage your loaded plugins and managers;  
3. A plugin to load to try it out!

Somewhere in your application, write this snippet of code:

```java
//Somewhere in the application
PlugfaceContext context = new DefaultPlugfaceContext();

PluginManager manager = new DefaultPluginManager(context);

manager.setPluginFolder("/path/to/plugins");

manager.setPermissionsFile("/path/to/permissions.properties"); //optional if your plugins require special permissions

List<Plugin> loaded = manager.loadplugin(true); //true sets the autoregister fag, automatically inserting the 
                                                //plugins in the context
manager.startAll();  
```

This will instanciate a new PlugfaceContext (using the default implementation DefaultPlugfaceContext) and a new DefaultPluginManager.
It then sets the plugin folder from where to load all the plugins, and optionally sets a permission file from where plugin-specific permissions can be specified (see [Plugin Sandbox](https://github.com/MatteoJoliveau/PlugFace/wiki/Plugin-Sandbox) for more infos).  
The `manager` then proceeds to load all the plugins in the folder that are then registered into the context. The `true` value passed to `loadPlugins()` triggers the **autoregister** flag, which automatically registers the plugins in the context. With a simple `startAll()` command the `manager` then starts all the plugins.

Thats it! PlugFace is running and your plugins are ready to be loaded!
***
### Plugins Quickstart

A plugin is a Java application that can be loaded and managed by PlugFace. You can do whatever you like in your plugin, have as many classes, packages and dependencies that you like and be as big as you want. There are only three important things that a plugin must respect:  
* It must have a class implementing the `Plugin` interface, either by directly implementing the interface or by extending `DefaultPlugin` or `SimplePlugin`. This will be the main entrypoint for the application to register and manage the plugin.
* It must be package as a self contained Jar file. Every external dependency must be included in the archive and must not be installed in the main application classpath. 
* It must implement as `ExtensionMethod` all the methods an application has specified as required extensions. Part of the strenght of PlugFace is to be able to be expanded in an application-specific way. Plugins targeting a specific product that uses PlugFace as its plugin system must comply to that.

Here is a quick example of a test plugin:
```java
package com.matteojoliveau.test;

import com.matteojoliveau.plugface.Plugin;
import com.matteojoliveau.plugface.PluginConfiguration;
import com.matteojoliveau.plugface.impl.DefaultPluginConfiguration;

public class Test implements Plugin<String, String>{
    
    private final String name;
    private PluginConfiguration pluginConfiguration;
    
    public Test() {
        this.name = "testPlugin";
        this.pluginConfiguration = new DefaultPluginConfiguration();
    }

    public void start() {
        System.out.println("Hello I am a test plugin!");
    }

    public void stop() {
        System.out.println("The test plugin is stopping...");
    }

    public String execute(String s) {
        return "The string is " + s;
    }

    public PluginConfiguration getPluginConfiguration() {
        return pluginConfiguration;
    }

    public void setPluginConfiguration(PluginConfiguration pluginConfiguration) {
      this.pluginConfiguration = pluginConfiguration;
    }

    public String getName() {
        return name;
    }

    @ExtensionMethod
    public void sayHello(String name) {
        System.out.println("Hello " + name + "!");
    }
}
```

The `start()` is the equivalent of `main()` in a standard Java application. It's the method called by `PluginManager` to start the execution of the plugin.  
`stop()` work in a similar but opposite way, implementing the routines needed to gracefully stop the plugin.  
`execute()` is useful to run operations that accept inputs and return outputs. Its input and output types must be declared in the `Plugin<>` implementation signature. In this example, `Plugin<String, String>` means that the Plugin accepts a String and returns a String. The signature is `Plugin<Input, Output>`.
The other methods are configuration methods. See the [Plugin]() Wiki page for more details.  
`sayHello()` is an extra method not defined by the `Plugin` interface. An application can specify the extensions that it requires the plugins to implement. Marking a method with the annotation `@ExtensionMethod` make the method discoverable by the application so that it can be executed by calling `manager.execExtension(pluginName, methodName, param1, param2...)`.