**NOTE: Unfortunately, Doppio was not accepted into Google Summer of Code 2014. However, the projects below are still great ideas, should anyone wish to work on them!**

Doppio is a full-featured Java Virtual Machine interpreter written in TypeScript, a typed dialect of JavaScript, that runs in the browser. It adheres closely to the Java Virtual Machine specification in order to have compatibility with unmodified programs and languages that run on the JVM.

Because Doppio is written and maintained by a very small team, your Google Summer of Code project has the possibility of making a large impact on our users. You will also have the ability to poke at portions of the code base not directly relevant to your project, if you wish. Previous GSoC students have improved our build process and fixed bugs that weren't directly related to their projects.

### Ideal Skills

These skills apply to all of the ideas below.

* Experience with JavaScript (We use [TypeScript](http://www.typescriptlang.org/), but it maps directly into JavaScript. You'll quickly learn to love it. :) )
* Experience with Java
* The ability to recover from terrible unexpected surprises lurking in the deep dark of most complex systems (this includes the JVM specification, the Java Class Library, and Doppio itself).

# Ideas

We have a large number of ideas, but only a few developers on the project to implement them. Below, we list the most significant ideas that are currently on our wishlist. Outside of this list, there are a million different directions in which you can take your project; Doppio opens the door to many possibilities!

## Improve Doppio's native method interface

**Note:** This is now already done. :smile: 

When you run a Java program, it interacts with classes in the Java Class Library that are mostly written directly in Java. However, a small portion of methods in the Java Class Library are actually written in C++. Doppio must reimplement these methods directly in JavaScript.

Currently, all of these native methods [live in one file](https://github.com/int3/doppio/blob/master/src/natives.ts), which works fine for now. However, a number of users want to be able to write their *own* native methods for the programs they run on Doppio. Right now, these users must fork Doppio and modify the `natives.ts` file directly. This is not a good solution.

This project would:
* Propose a way to break up the `natives.ts` file into modules.
* Propose a way to allow users to specify their own native method modules.
* Implement this modular system.
* Migrate Doppio's `natives.ts` file to this modular system.

### Technical Challenges

You will need to learn how Doppio invokes native methods living in the `natives.ts` file, including how we deal with asynchronous browser operations that may need to occur in the middle of these methods. You may also need to integrate your module system into the classloader to allow Doppio to lazily load native method modules as they are required.

### Ideal Skills

* General understanding of how virtual machines work.
* Understanding of how asynchronous (callback-based) web browser APIs work.

## Interoperability with GWT's JSNI

GWT is the [Google Web Toolkit](http://www.gwtproject.org/). GWT compiles Java code directly to JavaScript. Unlike Doppio, GWT does not provide programs with operating system abstractions such as the file system or network sockets. GWT also does not support running existing Java software, multithreaded code, or simulating synchronous blocking Java APIs in terms of the asynchronous APIs available in the browser.

However, GWT has a fairly extensive standard library, and a well documented interface for crossing the Java<->JavaScript boundary called the [JSNI](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJSNI.html).

This project would involve:

* Investigating the feasibility of supporting JSNI methods in Doppio.
* Proposing an architecture for calling JSNI methods from Doppio.
* Implementing this architecture in Doppio.

### Technical Challenges

You will need to learn the difference between how Doppio's native methods work, and how GWT's native methods work. You will also need to reconcile differences between how Doppio and GWT represent Java objects in JavaScript, and write functionality to convert between the two.

It is also entirely possible that supporting JSNI in its full generality is too much for a summer project. You will need to take responsibility for determining how much of the problem that you can bite off in one summer.

### Ideal Skills

* Familiarity with JavaScript data structures, features, and limitations.
* Familiarity with how language implementations represent objects in the language at a low level.

## Java 7/8 Support

Doppio currently implements the Java Virtual Machine as described in [The Java Virtual Machine Specification, Second Edition](http://docs.oracle.com/javase/specs/jvms/se5.0/html/VMSpecTOC.doc.html). In order to support Java 7 and Java 8, it will need to update to [The Java Virtual Machine Specification Java SE 7 Edition](http://docs.oracle.com/javase/specs/jvms/se7/html/index.html).

To do this completely, you would need to:
* Add support for the new `invokedynamic` opcode.
* Add support for new items in the `ConstantPool`.
* Migrate our existing native methods for the Java 6 Java Class Library to the Java 7 or Java 8 Java Class Library.
* Identify any other areas of the JVM that need to be altered to support the updated version of the JVM.

In reality, we expect a GSoC project to identify a portion of this upgrade that can be implemented over the summer without breaking compatibility with Java 6.

### Technical Challenges

You will need to become intimately familiar with Doppio's control flow (method calls, exceptions, native methods, etc) and the differences between the JVM versions.

### Ideal Skills

* Familiarity with how language runtime systems and/or virtual machines operate.
* Ability to understand the technical writing contained in the JVM Specification (it takes a bit to get used to).

## Move socket support into separate library.

Over the last summer, we had an excellent Google Summer of Code student implement Java's TCP socket API in Doppio using WebSockets. As a result, Doppio can communicate over the network to other programs.

However, this work is tightly coupled with Doppio itself. As a result, it cannot be reused for other language implementations or from within JavaScript easily.

This work would take the existing socket support, and:

* Move it into a separate library.
* Implement a relevant portion of the [Node Socket API](http://nodejs.org/api/net.html#net_class_net_socket) using WebSockets.
* Change Doppio's networking implementation to use this library.

### Technical Challenges

You will need to become very familiar with Node's socket API, including any odd corner cases or design decisions. Ideally, your implementation will be able to reuse any existing unit tests present in the NodeJS source code.

You will also need to become familiar with how Doppio's native methods work in order to reimplement the needed methods in terms of the new library.

### Ideal Skills

* Familiarity with TCP sockets.
* Familiarity with WebSockets, and how they differ from vanilla TCP connections.
* Experience using Node, especially the Socket API.

## Build a Stepping Debugger

Doppio lacks any sophisticated debugging support. Whenever we discover a bug or odd behavior, we need to creatively set breakpoints in a JavaScript debugger to isolate the issue, which takes much longer than it should.

This project would implement a stepping debugger in Doppio. Meaning, a Doppio developer will be able to specify a location that Doppio should pause execution on, and then step through the bytecode instructions -- one by one.

The interface would be a web page, and should display information that debuggers typically present, e.g.:

* Information about the *stack* (methods on the stack, local variables, etc.)
* Information about the *current method* (current bytecode instruction, instructions in the method, etc.)
* Information about *objects* referenced from the stack / classes / etc.
* Information about *other threads* that are currently executing.

Since completing this project would likely take longer than a summer, the student will determine a part of this project to tackle over the summer. We suggest focusing on the interface and how you present the data before implementing the actual stepping debugger.

### Technical Challenges

The main challenge to this work is *not* that it requires significant changes to Doppio. The main challenge is actually collecting and presenting all of the information required to make the debugger useful. Doppio exposes all of the information required for this interface, but the student will need to learn how to collect this into one place and present it effectively.

### Ideal Skills

* Experience with debuggers and their typical user interface.
* Web development skills, especially having an eye for clearly presenting data.
* Familiarity with programming language implementation.
