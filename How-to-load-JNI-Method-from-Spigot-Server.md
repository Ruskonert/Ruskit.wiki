Complete Java-based source code, such as the Minecraft Plugin, does not use native functions such as JNI (for example, those designed in languages such as C and C ++, which are often referred to as JNI techniques), and most can be run inefficiently. However, this is necessary if you need low-level access, operating system data, and fast throughput.<br>
As usual, Most call the native method after loading the library using `System.load(libname)` or `System.loadLibrary(libname)`. However, if you do not have this initial step, you can cause Link Error.<br><br>
Server platforms based on CraftBukkit such as Spigot don't fully reload the resources of the plugin, Among them are JVM resources related to Java Native Interface (JNI). Therefore, plug-ins based on the server platform must have a separate framework to manage the JNI libraries. So, if these platforms are not designed, your server may not be running securely when using the JNI Method.

If you want to load a method using JNI, you can safely call it using the `@SafetyExecutable` annotation.<br><br>
So you don't have to call the function like `System.load()` every time unless you don't this.
The example below describes an example source code that safely calls native methods through the `"MyJniLibrary"` library file,

```java
package io.github.ruskonert;

import io.github.ruskonert.ruskit.sendbox.ExternalExecutor;
import io.github.ruskonert.ruskit.sendbox.SafetyExecutable;
import org.jetbrains.annotations.Nullable;

public class MyJNIClass extends ExternalExecutor
{
    private static MyJNIClass i = new MyJNIClass();
    public static MyJNIClass getInstance()
    {
        return i;
    }

    @Nullable
    @Override
    public Object onInit(@Nullable Object handleInstance)
    {
        super.onInit(this);
        return true;
    }

    @SafetyExecutable(libname="MyJniLibrary")
    private native void customJNIMethodV(String a0);

    @SafetyExecutable(libname="MyJniLibrary")
    private native String customJNIMethodS(int a0, String a1);

    @SafetyExecutable(libname="MyJniLibrary")
    private native void customJNIMethodB(byte[] a0);
}
```
The source code inherits `ExternalExecutor` and passes the value to the parameter via the `onInit(obj)` function, Therefore, `ExternalExecutor` can determine the annotation and indirectly connect external libraries.
```Java
package io.github.ruskonert;

import io.github.ruskonert.ruskit.plugin.IntegratedPlugin;
import org.jetbrains.annotations.Nullable;

public class MyPlugin extends IntegratedPlugin
{
    @Nullable
    @Override
    public Object onInit(@Nullable Object handleInstance) {
        ...
        this.registerSustainableHandlers(MyJNIClass.class);
        System.out.println(MyJNIClass.getInstance().call("customJNIMethodS", 0, "boo"));
        ...
    }
}

```
`ExternalExecutor` is part of the `Activator` interface and is considered part of the `SustainableHandler` type in the RuskitEngine.
Therefore, you have to register in the plugin class you want to hook into. After designing the class, register the corresponding `SustainableHandler` type through the register function defined in the plugin class inherited to `IntegratedPlugin`.

