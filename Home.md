First and foremost, read the **[[Doppio Developer Guide]]**!

Also check out our ideas for [[Google Summer of Code 2013]], or peruse the Doppio [[Successes]].

## Java Information
* [SE5 Spec](http://docs.oracle.com/javase/specs/jls/se5.0/html/j3TOC.html)
    * [JVM Opcodes](http://docs.oracle.com/javase/specs/jvms/se5.0/html/Instructions2.doc.html)
    * [.class file spec](http://docs.oracle.com/javase/specs/jvms/se5.0/html/ClassFile.doc.html)
* [SE7 Spec](http://docs.oracle.com/javase/specs/jvms/se7/html/index.html)
* [Wikipedia's .class file page](http://en.wikipedia.org/wiki/Java_class_file)
* [High-level overview of how the JVM works](http://www.ibm.com/developerworks/ibm/library/it-haggar_bytecode/)

## Tracing Hotspot Execution

* For (slow) bytecode tracing, download the debug build [here](http://download.java.net/jdk6/6u25/promoted/b03/index.html) and run with `-XX:+TraceBytecodes`
* For faster method tracing: https://github.com/int3/dsjt
* Of course, a debugger (like [jdb](http://docs.oracle.com/javase/1.5.0/docs/tooldocs/windows/jdb.html)) is useful too

## Profiling Javascript Engines

* Useful Node flags:
    * `--trace-bailout --trace-opt --trace-deopt --code-comments` -- inspect JIT behavior
    * `--prof` (Parse profile dump using [nprof](https://github.com/bnoordhuis/node-profiler)) -- find the most heavily-used functions

## Past and Present Design Docs
_May be a work-in-progress, or simply out of date._
 * [[ClassFile Guarantees]]
 * [[Implicit Function Calls in the JVM]]
 * [[WebWorker Partitioning and Message Design]]