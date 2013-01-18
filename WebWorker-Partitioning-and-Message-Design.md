We are moving toward running the core JVM worker inside of a WebWorker in the browser. By doing this, the main JavaScript thread is not blocked when the JVM is running, which prevents the browser from locking up during particularly intensive operations.

## The Partition
Below, we describe the responsibilities partitioned between the main JavaScript thread and the JVM WebWorker.

### Responsibilities of the Main JavaScript Thread
The main JavaScript thread is the "home" of the following things:
* **Terminal**: This includes terminal input/output, logic, and programs (e.g. `ls`).
* **File system**: This includes downloading files into the file system, storing them into the filesystem, local storage support, etc. In the event that we support multiple concurrent JVM instances, this will allow us to provide a consistent filesystem among JVMs. It also prevents us from segmenting our filesystem abstraction midway, since local storage is only accessible from the main JavaScript thread.
* **GUI**: This includes DOM manipulation, buttons on the webpage, etc. While we have no support for these things in Doppio thus far, it is not far off imo. :)

### Responsibilities of the JVM WebWorker
The JVM WebWorker is responsible for core JVM logic. It has to communicate with the main JavaScript thread for input/output purposes (for files, stdin/out/err, etc).

## Types of Messages
With the responsibilities above in mind, we imagine that the following message types will flow between the JVM WebWorker and the main JavaScript thread. We document the "instigator(s)" of each message in square brackets, where the "instigator" is the thread that starts a simple one-way or two-way exchange.

Some of these messages have fixed callbacks (e.g. JVM Start/Finish, filesystem request handlers in the main JS thread). Others will have dynamic callbacks that are registered with the entity responsible for processing received messages (e.g. Node API calls from the JVM).

* **JVM Start** [Main]: The main JavaScript thread tells the JVM to run a program with this message. The payload also contains the arguments to send to the program.
* **JVM Finish** [JVM]: When the JVM finishes running a program instigated with the JVM Start message, it will communicate the return value to the main JavaScript thread using this message type.
* **File API Messages** [JVM]: Since we currently emulate the NodeJS API for file operations for compatibility reasons, there will be one message type for each NodeJS file API command we support.
* **Input Prompt** [JVM]: When the JVM needs input, it will send this message to the main JavaScript thread and wait for a response.
* **Standard Out/Err** [JVM]: When the JVM needs to print to standard input or standard error, it will use one of these message types. The main JavaScript thread is free to style these two message types differently from one another (e.g. making standard error red).
* **GUI Events** [JVM/Main]: (For when we add DOM manipulation and such) When the JVM wants to query the DOM in some manner, it'll send a message off to the main JavaScript thread. It'll also send a message if it wants to set a listener on a DOM item. When an event is fired on a DOM item that the JVM is listening to, the main JavaScript thread will send a message to the JVM.

## Proposed Future Messages
Here's an idea for a message that changes how we process input:
* **Standard In** [Main]: This contains the input typed by the user on the console. At the moment, our JVM is structured such that this input is only processed when requested by the JVM. We may want to switch to a model where it is consistently sent to the JVM to support a `CTRL+C` shortcut equivalent to kill the JVM, in which case the main thread is the message instigator.

## Message Structure
All messages sent between the WebWorker and the main JavaScript thread are simple strings. Thus, we will communicate with a simple JSON protocol.

All messages will be in the following form:
```
{ handlerID: 3,
  responseHandlerID: 4,
  message: {payload here} }
```

If the message does not warrant a response, there will be no `responseHandlerID` field in the JSON object. Each message type with a fixed callback will have a fixed `handlerID`. These fixed numbers will be determined at compile time, since the version of the JVM WebWorker and the GUI frontend will always match.

When a thread receives a message, it will look up the callback function using the `handlerID`, and will call it with two arguments: the message payload, and the `responseHandlerID` (if specified). The response will be sent with the `handlerID` set to the `responseHandlerID` of the original request.

## Registering Dynamic Callbacks
At certain points, the JVM thread will need to register a callback dynamically for certain event types. For example, the JVM will need to tell the entity responsible for message processing on its end what to do when it receives a file it requested.

To do this, the entity responsible for message processing will allow the JVM to register a callback when it sends a message with a non-fixed callback handler to the main JavaScript thread. It will store the callback into the callback table, and send the key to the JavaScript thread as the `responseHandlerID`.

## Fixed HandlerIDs
Below, we document each fixed handler ID on the JVM and JavaScript thread side. The actual numerical value of the handler ID is not important, as it is determined by the order in which we specify these in `message_handler.coffee`.

### Fixed JVM Handlers
<table>
  <tr>
    <th>Event</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>java</td>
    <td>Runs the JVM on a particular program with the given arguments. Sends a message to the response handler when done.</td>
    <td><tt>{ handlerID:1, responseHandlerID:203, message:{ class: "classes/test/FileOps", classpath: ".:vendor/classes", args: ["arg1", "arg2"] }}</tt></td>
  </tr>
  <tr>
    <td>list_cache</td>
    <td>Returns the contents of the class cache to the response handler.</td>
    <td><tt>{ handlerID:4, responseHandlerID:203 }</tt></td>
  </tr>
  <tr>
    <td>clear_cache</td>
    <td>Clears the contents of the class cache.</td>
    <td><tt>{ handlerID:5 }</tt></td>
  </tr>
  <tr>
    <td>javap</td>
    <td>Runs the java disassembler on the given class. Sends a message to the response handler when done.</td>
    <td><tt>{ handlerID:5, responseHandlerID: 43, message:{ class: "classes/test/FileOps" } }</tt></td>
  </tr>
  <tr>
    <td>test</td>
    <td>Runs the specified unit tests, or runs all tests. Sends a message to the response handler when done.</td>
    <td><tt>{ handlerID:6, responseHandlerID: 22, message:{ tests:["all"] } }</tt></td>
  </tr>
  <tr>
    <td>preload</td>
    <td>Preloads the specified classes using the specified classpath. Sends a message to the response handler when done.</td>
    <td><tt>{ handlerID:7, responseHandlerID: 3, message:{ classpath:"", classes:[] } }</tt></td>
  </tr>
</table>

### Fixed Main JavaScript Thread Handlers
<table>
  <tr>
    <th>Event</th>
    <th>Description</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>stdin/input prompt</td>
    <td>The JVM prompts for input. I believe this also has a cap on the number of bytes you send back; I'll update when I know for certain.</td>
    <td><tt>{ handlerID:1, responseHandlerID:34, message:{ n_bytes: 3 }}</tt></td>
  </tr>
  <tr>
    <td>stdout</td>
    <td>The JVM wants something to be printed to standard out.</td>
    <td><tt>{ handlerID:2, message:{ text:"Message to print goes here." }}</tt></td>
  </tr>
  <tr>
    <td>stderr</td>
    <td>The JVM wants something to be printed to standard error.</td>
    <td><tt>{ handlerID:3, message:{ text:"Message to print goes here." }}</tt></td>
  </tr>
  <tr>
    <td>node.fs.stat</td>
    <td>A call to <tt>node.fs.stat</tt>.</td>
    <td><tt>{ handlerID:4, responseHandlerID:6, message:{ path:"/home/doppio/welcome.txt" }}</tt></td>
  </tr>
</table>