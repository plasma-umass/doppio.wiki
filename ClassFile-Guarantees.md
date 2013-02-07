If you have a `ClassFile` object in Doppio, what can you safely do?

You can check if the class is initialized by using its `is_initialized` method. Note that, at the moment, you need to pass this method `rs`. I may change this in the future. :-)

### Class Initialization
When you initialize a class, what else gets initialized/loaded?

* `Array` type: After initializing an `Array` type, its component class is guaranteed to be loaded, but may not be initialized.
* Reference (non-primitive) class: After initializing a reference class, its super classes will be initialized. Its interfaces are guaranteed to be loaded, but may not be initialized.
* Primitive class: Primitive classes can be created synchronously through `class_lookup`. They don't have any initialization or references to other classes.

### Class Loading

* `Array` type: Arrays have no initialization, so a loaded `Array` type is already initialized (so, see the above section for details).
* Reference (non-primitive) class: After loading a reference class, its super classes and interfaces will be loaded.
* Primitive class: Same answer as above.