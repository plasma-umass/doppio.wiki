Doppio is a full-featured Java Virtual Machine interpreter written in TypeScript, a typed dialect of JavaScript, that runs in the browser. It adheres closely to the Java Virtual Machine specification in order to have compatibility with unmodified programs and languages that run on the JVM.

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
* Migrate Doppio's `natives.ts` file to this modular system.

### Technical Challenges

You will need to learn how Doppio invokes native methods living in the `natives.ts` file, including how we deal with asynchronous browser operations that may need to occur in the middle of these methods. You may also need to integrate your module system into the classloader to allow Doppio to lazily load native method modules as they are required.

### Ideal Skills

* General understanding of how virtual machines work.
* Understanding of how asynchronous (callback-based) web browser APIs work.

## Interoperability with GWT's JSNI

## Improve Doppio's threading support

## Move socket support into separate library.

## Build a Stepping Debugger
