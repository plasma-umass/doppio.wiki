Doppio is a full-featured Java Virtual Machine interpreter written in TypeScript, a typed dialect of JavaScript, that runs in the browser. It adheres closely to the Java Virtual Machine specification in order to have compatibility with unmodified programs and languages that run on the JVM.

Because Doppio is written and maintained by a very small team, your Google Summer of Code project has the possibility of making a large impact on our users. You will also have the ability to poke at portions of the code base not directly relevant to your project, if you wish. Previous GSoC students have improved our build process, fixed bugs when they found them, and made us feel bad about parts of the code base that we try to forget about. :)

### Ideal Skills

These skills apply to all of the ideas below.

* Experience with JavaScript (We use [TypeScript](http://www.typescriptlang.org/), but it maps directly into JavaScript. You'll quickly learn to love it. :) )
* Experience with Java
* The ability to recover from terrible unexpected surprises lurking in the deep dark of most complex systems (this includes the JVM specification, the Java Class Library, and Doppio itself).

# Ideas

We have a large number of ideas, but only a few developers on the project to implement them. Below, we list the most significant ideas that are currently on our wishlist. Outside of this list, there are a million different directions in which you can take your project; Doppio opens the door to many possibilities!

## Improve Doppio's native method interface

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

## Java 7 Support

## Improve Doppio's threading support

## Move socket support into separate library.

## Build a Stepping Debugger
