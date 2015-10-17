Running Java-methods from JavaScript
====================================
If you want to use Doppio to run Java-methods or using Java-classes so you are on the right page. Here you can find out step-by-step guide how to build Doppio and how to use this build for running Java from JavaScript in browser. Also there are notices which extend [Doppio Developer Guide](https://github.com/plasma-umass/doppio/wiki/Doppio-Developer-Guide).

Clone and compile Doppio
------------------------
At first you have to build Doppio. Just clone it from [Doppio GitHub](https://github.com/int3/doppio) and create a release build of it. You can find out how to build Doppio on the [Doppio's README](https://github.com/plasma-umass/doppio/blob/master/README.md).

*Be sure that you are using NodeJS v0.10.x (x >= 40).*

Now you have `doppio/build/release` folder. There is `vendor` folder that contains everything additional libraries and files which you need.

Configure HTTP-server
---------------------
You can use any HTTP-server but for this guide the simplest way to show work of Doppio is using NodeJS http-server. 

So, just type a command: `npm install -g http-server`

This command will install simple NodeJS http-server that we will use for our Doppio frontend example.

Create and copy files for Doppio example
----------------------------------------
Just create a folder where you will put all files for this example. Let's call it `doppio-example`.

Copy `doppio/build/release` to `doppio-example`.

Rename `release` to `doppio`. Just to make our example to be more clear.

Create a file `doppio-example\index.html` that will contain all frontend configuration. Put to this file the next code:
```html
<html>
<head>
  <script type="text/javascript" src="doppio/vendor/browserfs/dist/browserfs.min.js"></script>
  <script type="text/javascript" src="doppio/doppio.js"></script>
  <script type="text/javascript">
    // create a virtual file system for frontend JS
    var mfs = new BrowserFS.FileSystem.MountableFileSystem();
    var fs = BrowserFS.BFSRequire('fs');
    BrowserFS.initialize(mfs);

    // store files of folder /tmp in memory
    mfs.mount('/tmp', new BrowserFS.FileSystem.InMemory());
    // store files of folder /home in LocalStorage
    mfs.mount('/home', new BrowserFS.FileSystem.LocalStorage());
    // retrieve files of folder /sys via XmlHttpRequest according records of doppio/listings.json
    // all this file-paths will be prefixed with 'doppio/'
    mfs.mount('/sys', new BrowserFS.FileSystem.XmlHttpRequest('listings.json', 'doppio/'));

    // initialise JVM with next settings
    new doppio.JVM({
      bootstrapClasspath: ['/sys/vendor/java_home/classes'],
      classpath: ['/sys'],
      javaHomePath: '/sys/vendor/java_home',
      extractionPath: '/tmp',
      nativeClasspath: ['/sys/src/natives'],
      assertionsEnabled: false
    }, function(err, jvmObject) {
      // here you can use jvmObject as Java Virtual Machine
    });      
  </script>
</head>
<body></body>
</html>
```

When you have done creating of `doppio-example` directory you can try it. Just run next commands:
```bash
cd <PATH_TO_DOPPIO_EXAMPLE>
http-server
```

After this open your browser and go to the page `http://localhost:8080`. If there are no errors in the developer console of your browser so you've done current steps correctly.

Create Java class, compile it and make accessible for Doppio
------------------------------------------------------------
Now we have to create simple Java-class. Let's name it `SimpleExample.java`. This class contains only one static function that returns just String value. There is a code of this class:
```java
public class SimpleExample {
  public static String hello() {
    return "Hello from Java.";
  }
}
```

Compile it. And after this you will have a file `SimpleExample.class`. Put this file to `doppio-example\doppio` folder.

Make this file accessible from virtual `\sys` folder. So we have to change our `listings.json` file to make it accessible for BrowserFS. Just add `"SimpleExample.class":null` to listings.json. And the beginning of this file will look like:
```json
{"SimpleExample.class":null, "browser":{"fs.js":null,"path.js":null,"require_config.js"...
```

Now Doppio can download and use this file as Java-class.

Run Java method and use returned value
------------------------------------------
We have to use `jvmObject` to initialise class SimpleExample and run its static method. Just insert this code to callback-function of JVM initialisation:

```javascript
// look for class and initialise this
jvmObject.getSystemClassLoader().initializeClass(jvmObject.firstThread, 'LSimpleExample;', function(cls) {
  // look for method and run this
  var m = cls.methodLookup(jvmObject.firstThread, 'hello()Ljava/lang/String;');
  jvmObject.firstThread.runMethod(m, [], function (e, rv) {
    // read rv (returned value) and compile it to regular JavaScript String
    var message = rv.fields['Ljava/lang/String;value'].array.map(
      function(c) {return String.fromCharCode(c)}
    ).join('');

    alert(message);
  });
});
```

Now when you open `http://localhost:8080` browser alerts message "Hello from Java.". 

That's done.