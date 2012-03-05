## TODOs
* Choose a sexier name (Wikipedia's [List of Coffee Beverages](http://en.wikipedia.org/wiki/List_of_coffee_beverages), and the pages it links to, might provide some ideas)
  * There _has_ to be a pun on coffee and java. It's a requirement.
* Write the one page tech report (due Wednesday 2/22)
  * Assuming we're not doing the thing in Word, let's check the file in here in a separate 'bare' branch (like `gh-pages`).
* Everything else

## Useful Links
* [JVM Opcodes](http://java.sun.com/docs/books/jvms/second_edition/html/Mnemonics.doc.html) ([with details](http://java.sun.com/docs/books/jvms/second_edition/html/Instructions2.doc.html))
* [.class file spec](http://java.sun.com/docs/books/jvms/second_edition/html/ClassFile.doc.html)
* [Wikipedia's .class file page](http://en.wikipedia.org/wiki/Java_class_file)
* [High-level overview of how the JVM works](http://www.ibm.com/developerworks/ibm/library/it-haggar_bytecode/)

## Pretty-printing the function call chain

Pipe the output of `runner.coffee` into some temp file, and then:

    #! /usr/bin/env python
    
    lines = open('tmp').readlines()

    indent = 0
    for l in lines:
      l = l.strip()
      if 'entering' in l:
        print ('  ' * indent) + l
        indent += 1
      elif 'method end' in l:
        indent -= 1