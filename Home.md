## Useful Links
* [JVM Opcodes](http://docs.oracle.com/javase/specs/jvms/se5.0/html/Instructions2.doc.html)
* [.class file spec](http://docs.oracle.com/javase/specs/jvms/se5.0/html/ClassFile.doc.html)
* [Wikipedia's .class file page](http://en.wikipedia.org/wiki/Java_class_file)
* [High-level overview of how the JVM works](http://www.ibm.com/developerworks/ibm/library/it-haggar_bytecode/)

## Tracing Hotspot Execution

* For (slow) bytecode tracing, download the debug build [here](http://download.java.net/jdk6/6u25/promoted/b03/index.html) and run with `-XX:+TraceBytecodes`
* For faster method tracing: https://github.com/int3/dsjt