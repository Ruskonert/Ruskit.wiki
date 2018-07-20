When you first create a plugin for the first time, You will inherit the `JavaPlugin` class. This is a great way too. However, `Ruskit` provides different frameworks and utilities for designing plugins, One such tool is the `IntegratedPlugin` class.<br><br>
This is how you design your custom class to use an existing regular plugin:
```Java
package io.github.ruskonert;

import org.bukkit.plugin.java.JavaPlugin;

public class MyJNIClass extends JavaPlugin
{
    @Override
    public void onEnable() {
        ...
    }

    @Override
    public void onDisable() {
        ...
    }
}

```
This method allows you to override the basic methods such as `onEnable()` and `onDisable()`. The `IntegratedPlugin` contains the tools you primarily d# esign. Examples include outputting plugin messages, designing persistent tasks, and command line help for users.
