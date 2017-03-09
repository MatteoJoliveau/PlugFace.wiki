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

PluginManager manager = new PluginManager(context);

manager.setPluginFolder("/path/to/plugins");
manager.setPermissionsFile("/path/to/permissions.properties"); //optional

List<Plugin> loaded = null;
try {
    loaded = manager.loadPlugins();
} catch (IOException e) {
    e.printStackTrace();
}

for (Plugin p : loaded) {
    context.addPlugin(p.getName(), p);
}

manager.startAll(); 
```

This will instanciate a new PlugfaceContext (using the default implementation DefaultPlugfaceContext) and a new PluginManager.
It then sets the plugin folder from where to load all the plugins, and optionally sets a permission file from where plugin-specific permissions can be specified (see [Plugin Sandbox](https://github.com/MatteoJoliveau/PlugFace/wiki/Plugin-Sandbox) for more infos).  
The `manager` then proceeds to load all the plugins in the folder that are then registered into the context. With a simple `startAll()` command the `manager` then starts all the plugins.

Thats it! PlugFace is running and your plugins are ready to be loaded!
***
### Plugins Quickstart

A plugin is a Java application that can be loaded and managed by PlugFace. You can do whatever you like in your plugin, have as many classes, packages and dependencies that you like and be as big as you want. There are only three important things that a plugin must respect:  
* It must have a class implementing the `Plugin` interface. This will be the main entrypoint for the application to register and manage the plugin.
* It must be package as a self contained Jar file. Every external dependency must be included in the archive and must not be installed in the main application classpath. 
* It must implement as `ExtensionMethod` all the methods an application has specified as required extensions. Part of the strenght of PlugFace is to be able to be expanded in an application-specific way. Plugins targeting a specific product that uses PlugFace as its plugin system must comply to that.

Here is a quick example of a test plugin:
```java
package com.matteojoliveau.test;

import com.matteojoliveau.plugface.PlugfaceContext;
import com.matteojoliveau.plugface.Plugin;
import com.matteojoliveau.plugface.PluginConfiguration;
import com.matteojoliveau.plugface.impl.DefaultPluginConfiguration;

public class Test implements Plugin{
    
    private String name;
    private PluginConfiguration pluginConfiguration;
    private PlugfaceContext context;
    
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

    public PluginConfiguration getPluginConfiguration() {
        return pluginConfiguration;
    }

    public void setPluginConfiguration(PluginConfiguration pluginConfiguration) {
      this.pluginConfiguration = pluginConfiguration;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
      this.name = name;
    }

    public PlugfaceContext getContext() {
        return context;
    }
    
    public void setContext(PlugfaceContext context) {
        this.context = context;
    }
}
```

The `start()` is the equivalent of `main()` in a standard Java application. It's the method called by `PluginManager` to start the execution of the plugin. `stop()` work in a similar but opposite way, implementing the routines needed to gracefully stop the plugin.  
The other methods are configuration methods. See the [Plugin]() Wiki page for more details.