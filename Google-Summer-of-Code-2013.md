**NOTE: This page is outdated. Please refer to our [[Google Summer of Code 2014]] ideas list for more up-to-date project ideas.**

*Doppio* is a full-featured Java Virtual Machine written in CoffeeScript, a dialect of JavaScript, that runs in the browser. It adheres closely to the Java Virtual Machine specification in order to have compatibility with most programs and languages that run on the JVM, such as Java, Scala, Kawa-Scheme, Jython, JRuby, Clojure, and more!

### Ideal Skills
These skills apply to all of the ideas below.
* Experience with JavaScript (We use [CoffeeScript](http://coffeescript.org/), but it maps directly into JavaScript)
* Experience with Java

# Ideas
We have a large number of ideas, but only a few developers on the project to implement them. Below, we list the most significant ideas that have been on our wishlist. Outside of this list, there are a million different directions in which you can take your project; *Doppio* opens the door to many possibilities!

## Cloud Storage Support
*Doppio* currently reads and writes files to the browser’s local storage. This mechanism allows JVM applications to access the same files when the user revisits the webpage on the same computer. With cloud storage support, *Doppio* could read and write files to the user’s Google Drive, Dropbox, Box, etc. account, which would allow JVM applications to access the same files regardless of where the user is accessing it from.

We already have a notion of a “file system” in the browser. This project would entail adding support for one or more cloud vendors into this file system.

### Technical Challenges
You may need to modify our file system implementation in order to support cloud storage. You may also want to expose a Java class that can be used by Java programs to log in to cloud storage providers and “mount” them to directories in our in-browser file system.

### Ideal Skills
* Experience interacting with RESTful web services/APIs

## Swing Support
[Swing](http://en.wikipedia.org/wiki/Swing_(Java\)) is the Java GUI toolkit. If a Java program has a graphical interface, it is probably implemented using Swing.

We would love for *Doppio* to support Swing programs. We envision that it would draw the graphical interface onto one or more 2D [HTML5 canvas elements](https://developer.mozilla.org/en-US/docs/HTML/Canvas).

Of course, full Swing support might take longer than a summer, so we can start with supporting simple one-window Swing applications and iterate from there.

### Technical Challenges
Swing requires you to define an implementation of core abstract classes, such as [SunGraphicsEnvironment](http://www.docjar.com/docs/api/sun/java2d/SunGraphicsEnvironment.html) and likely others.

The good news here is that these classes usually have well-defined interfaces; your job would be to fill them in so that your implementation mirrors the official implementation. Having a reference implementation makes this type of work a bit easier to manage.

### Ideal Skills
* Experience with simple 2D graphics programming
* Experience with developing interactive applications in the browser

## Frontend for a Learning Environment
Educators have expressed interest in *Doppio* as it could be used to provide students with a simple development environment that is accessible from the web browser. This frontend would remove the difficulty of setting up a development environment on school computers and the students’ computers themselves, which lowers the hoops that they have to jump through to begin coding. If you think about it, who hasn’t had to reinstall Eclipse mid-project?

There are a large number of directions in which you can take this project. We imagine that you could write a simple IDE that allows students to write and run projects in the browser. We can start with a simple one-file environment, and then expand it to support multiple files.

There are already great editors available (we like the free [Ace Editor](http://ace.ajax.org/#nav=about)) that support syntax highlighting and can be integrated into any webpage.

We also already have a file system that you can take advantage of for persistent storage. By using it, students would be able to resume their project if they visit the webpage again on the same browser on the same computer (and other computers if we implement cloud storage support...).

### Technical Challenges
You will need to interface with *Doppio* for compiling and running Java programs (essentially running `javac file.java`), and you would need to use our in-browser file system for reading/writing project files.

Other than that, the code for this frontend would likely be separate from *Doppio* itself, so you would be starting from a clean slate. You probably would not need to learn anything about *Doppio*’s internals, as you will just be using it as an application.

### Ideal Skills
* Experience with web design
* Experience with writing interactive applications in the web browser
* HCI experience helps, too

## Networking Support
Java applications are able to use sockets to communicate over the network. This project would entail adding networking support to Doppio by taking advantage of WebSockets. You would need to implement core networking methods in the Java Class Library in terms of WebSockets.

### Technical Challenges
For security reasons, WebSockets can only make outgoing connections -- meaning, you cannot receive connections from outside parties. Furthermore, WebSockets do not operate in the same manner as regular sockets; they use a different network frame format.

One way around WebSocket’s limitations is to only support outgoing connections from *Doppio*, and to reimplement core Java networking class methods to be able to handle WebSocket and regular socket requests. This functionality would enable applications running on the Oracle/OpenJDK JVM to interact with *Doppio* applications.

### Ideal Skills
* Experience working with the network stack at the frame level
* Experience with debugging network applications through packet inspection

## JIT Compilation
Currently, *Doppio* interprets JVM bytecodes. It would be great if it could compile JVM methods into JavaScript for execution using Just-In-Time (JIT) compilation.

Getting full-fledged JIT support would be an insane target to meet in a summer. You would likely start with a small goal, and iterate from there.

### Technical Challenges
There are a lot of obstacles in the way of JIT compilation in *Doppio*, including:

* **Asynchronicity**: A number of JVM operations / methods are asynchronous, which means you will need to be able to pause and resume execution somehow. We have ideas for grappling with this problem that we can discuss.
* **Interacting with interpreted methods**: The JIT is going to call interpreted methods from compiled methods, and visa-versa. There are some difficulties associated with switching between these two method types.
* **Debugging Support**: You would likely need/want to build in some debug support for compiled methods into *Doppio*, such as the ability to automatically compare execution output between the bytecode interpreter and the JITed methods.

### Ideal Skills
* Experience writing compilers / interpreters
* Knowledge of asynchronous operations in JavaScript and how they work (callbacks, etc)
* Understanding of how the JVM works regarding bytecodes, its stack-based architecture, etc.
* Some degree of insanity, as JIT Compilation would be a crazy project to choose. :)