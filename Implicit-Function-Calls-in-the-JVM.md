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

#### `<clinit>` May Occur
The following classes used inside the JVM may trigger a `<clinit>` in the contexts in which they are used. The location in the code that references them will need to be able to endure this.

* `java/lang/Thread`
  * **Guaranteed already initialized?**: No; referenced at JVM start.
  * **Can trigger `<clinit>`?**: Yes
* `java/lang/System`
  * **Guaranteed already initialized?**: No; referenced at JVM start.
  * **Can trigger `<clinit>`?**: Yes
* `java/lang/String`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: Yes
* `java/lang/reflect/Field`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: Yes
* `java/lang/Class`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: Yes
* `java/lang/reflect/Constructor`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: Yes
* `java/lang/reflect/Method`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: Yes

#### `<clinit>` Will Not Occur
For the following classes, preloading is sufficient for synchronous object construction. Those that have a `<clinit>` in their inheritance chain other than `Object` but are guaranteed to be initialized are documented in detail. A succinct "No" means "`<clinit>` is only present in the `Object` class of this class's inheritance hierarchy".

* `java/lang/Object`
  * **Guaranteed already initialized?**: Yes; we explicitly load and initialize the main class, which has `java/lang/Object` as its root
* `java/lang/ThreadGroup`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: No
* `java/lang/Throwable`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: No
* `java/lang/NoSuchFieldError`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: No
* `java/lang/NullPointerException`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: No
* `java/lang/Error`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: No
* `java/lang/NoSuchMethodError`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: No
* `java/lang/ArithmeticException`
  * **Guaranteed already initialized?**: No
  * **Can trigger `<clinit>`?**: No
* `java/lang/Cloneable`
  * **Guaranteed already initialized?**: It's an interface...
* `java/io/Serializable`
  * **Guaranteed already initialized?**: It's an interface...

## Custom ClassLoader

* **Location**: Occurs in `rs.load_class`; triggered by native method `java/lang/ClassLoader/resolveClass0`
* **Can run arbitrary code?**: Yes
* **Requires special failure handling?**: Yes; all errors/exceptions are modified into `ClassNotFoundException`. Can be handled by a special exception handler.

