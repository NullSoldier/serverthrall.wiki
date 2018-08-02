I'm writing this guide to help people understand how to use ServerThrall.


### What is Serverthrall?

ServerThrall is pretty simple. All it does is keep a copy of Conan Exiles dedicated server downloaded in a folder called vendor. ServerThrall is just a separate program that starts up and makes sure the server is running, and most of the features supported exist purely in the ServerThrall application and don't modify the Conan Exiles server itself.

That means, that regardless of ServerThrall managing your server can be done entirely through the server in the vendor folder, as if you weren't using ServerThrall at all.

### How do I configure or enable plugins?

All the functionality in ServerThrall are included in different plugins. These plugins are included in serverthrall.exe already. You don't need to install anything extra to get the plugins. All you need to do, is turn the plugins on by changing `serverthrall.config`. Every plugin has a section inside of serverthrall.config. Let's look at an example below.

```ini
[ServerConfig]
enabled = true
ServerName = Best Server Ever
AdminPassword > = ilovefruit
```

Imagine that this is inside your serverthrall.config file. The `[ServerSettings] tells serverthrall that the options after it belong to the ServerSettings plugin. The configuration options for each plugin, are determined by that plugin. Every plugin however, has the `enabled` option which enables that plugin. If enabled is false, that plugin will not run.

**_Note_**: As a side note, some plugins depend on other plugins. For instance, the ServerRestarter requires the RestartManager plugin to have `enabled=true` or else it cannot function. And likewise, ServerRestarter requires the Discord plugin to be enabled or it cannot send discord messages to your discord server.

Let's look at the documentation for ServerConfig here, https://github.com/NullSoldier/serverthrall/wiki/Server-Config-Plugin. You can see all the possible options for ServerConfig in the table under **Configuration**. From here, we can learn what options are possible for each section of the serverthrall.config file.

It tells us if we specify ServerName, this option will change the name of our conan server in the server list. If you scroll to the bottom of every plugins documentation, you can see a quick example of how you might configure your own server using this plugin.