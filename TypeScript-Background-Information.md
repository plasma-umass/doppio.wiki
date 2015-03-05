

Doppio is written in [TypeScript](http://www.typescriptlang.org), which is like JavaScript but with *type annotations*. Type annotations describe the types of function arguments, return values, and variables. TypeScript uses these annotations to check that your program is not doing anything illegal.

For example, in JavaScript, the following function adds two numbers:

```{javascript}
function add(num1, num2) {
  return num1 + num2;
}

add(5, 4); // Returns 9
```

However, JavaScript does not prevent you from calling `add` with non-numbers:

```{javascript}
add("hey", [1, 2, 4]); // Returns 'hey1,2,4'
```

TypeScript lets you declare that `add` takes in two numbers as arguments, and returns a number. If you do something illegal, it will warn you when you try to compile your program to JavaScript:

```{typescript}
function add(num1: number, num2: number): number {
  return num1 + num2;
}

add(5, 4); // Returns 9.
add("hey", [1, 2, 4]); // (6,5): error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
```

Once you've fixed your issue and the program compiles without issue, TypeScript will produce the following JavaScript file without the type annotations:

```{javascript}
function add(num1, num2) {
    return num1 + num2;
}
add(5, 4); // Returns 9.
```