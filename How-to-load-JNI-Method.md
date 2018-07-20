As usual, Most call the native method after loading the library using `System.load(libname)` or `System.loadLibrary(libname)`. However, if you do not have this initial step, you can cause Link Error.
If you want to load a method using JNI, you can safely call it using the `@SafetyExecutable` annotation.<br><br>
The example below describes an example source code that safely calls native methods through the `"MyJniLibrary"` library file:

```java
package io.github.ruskonert;

import io.github.ruskonert.ruskit.sendbox.ExternalExecutor;
import io.github.ruskonert.ruskit.sendbox.SafetyExecutable;
import org.jetbrains.annotations.Nullable;

public class MyJNIClass extends ExternalExecutor
{
    @Nullable
    @Override
    public Object onInit(@Nullable Object handleInstance)
    {
        super.onInit(this);
        System.out.println(this.call("customJNIMethodS", 0, "boo"));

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