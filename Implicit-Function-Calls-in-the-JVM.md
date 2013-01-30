There are a few places in the JVM where the spec specifies that a Java method must be invoked. This document attempts to document each of these locations.

I am noting this for one primary reason: Whenever we encountered one of these places, we used to run another main execution loop immediately and wait for it to finish. However, this is no longer feasible, as we have a number of asynchronous operations that may interrupt the execution of a Java method and expect that the main execution loop will handle it properly. This document will help remind us of the various locations where the JVM needs to interrupt a thread's execution to run something else.

Below, I will describe each location, and whether or not they can execute arbitrary code. If they can, then there's a darn good chance that they can trigger **any** weird special case we apply to normal execution.

## `<clinit>`

* **Location**: Specified in [Section 5.5 of the SE7 spec](http://docs.oracle.com/javase/specs/jvms/se7/html/jvms-5.html#jvms-5.5).
* **Can run arbitrary code?**: Yes
* **Requires special failure handling?**: Yes; all errors/exceptions are modified into `ExceptionInitializerError`. Can be handled by a special exception handler.

One of the troubling aspects of `clinit` is that it can be invoked anywhere inside the JVM where we construct an object of a new type or call a static method of a class that has not been initialized yet.

### Abnormal Trigger Locations

Below, I will note specific classes that are currently explicitly referenced within the JVM **outside of native methods and bytecodes**. These have the possibility of causing us the most trouble, as they occur outside of the two main execution environments (the bytecode loop and native method execution). If these classes can be referenced for the first time in these locations, then execution will be interrupted to load and initialize the class.

* `java/lang/Thread`:
* `java/lang/System`:
* `java/lang/String`:
* `java/lang/reflect/Field`:
* `java/lang/ThreadGroup`:
* `java/lang/Object`:
* `java/lang/Throwable`:
* `java/lang/NoSuchFieldError`:
* `java/lang/NullPointerException`:
* `java/lang/Class`:
* `java/lang/Error`:
* `java/lang/reflect/Constructor`:
* `java/lang/reflect/Method`:
* `java/lang/NoSuchMethodError`:
* `java/lang/Cloneable`:
* `java/io/Serializable`:
* `java/lang/ArithmeticException`:

## Custom ClassLoader

* **Location**: Occurs in `rs.load_class`; triggered by native method `java/lang/ClassLoader/resolveClass0`
* **Can run arbitrary code?**: Yes
* **Requires special failure handling?**: Yes; all errors/exceptions are modified into `ClassNotFoundException`. Can be handled by a special exception handler.

