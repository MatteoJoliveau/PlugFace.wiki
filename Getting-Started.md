# PlugFace Quickstart

Start using PlugFace **now**!  
It's really easy to import PlugFace in your application and start using plugins.  

**Before you start**, follow the instruction to [download](https://github.com/MatteoJoliveau/PlugFace/wiki/Download) PlugFace with the method of your choice. We reccomend downloading the latest `RELEASE` version to avoid build breaking and half implemented features.  
***WARNING*** PlugFace is **NOT** to be considered production ready until 1.0.0-RELEASE comes out.

***
To use PlugFace you will only need three things:  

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