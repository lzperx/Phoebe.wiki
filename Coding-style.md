Here are the general guidelines for the current project. 

**Encoding:** use UTF-8 for character encodings

**Line length:** a single line should not exceed 120 characters

**Indenting:** indent and align with spaces. 4 space indent, no TABs.

**Bracket style:** K&R style, example:
````
if (cond) {
    // Statement
} else {
   // Statement
}
````
**Whitespace:** 
* use whitespace before and after control flow statements (`for`, `while`, `if`, `else`, `switch`, `try`, `catch`):
````
if (cond) {}   // Correct

if(cond) {}    // Incorrect

if (cond){}    // Incorrect
````

*  use whitespace around binary operators (`+`, `-`, `*`, `/`, `%`, `||`, `&&`, `=`, `==`, `!=`, `<`, `>`, `<=`, `>=`):
````
a + b // Correct

a+b   // Incorrect
````

* no whitespace around calls. Method arguments are separated by a comma followed by a single space (both on declaration and on the callsite).
````
foo.bar(a, b, c) // Correct

foo.bar(a,b,c)   // Incorrect
````

**Naming:** standard Java conventions: 
* classes and interfaces are `PascalCase` (with no pre or suffix for interfaces)
* methods, variables and method arguments are `camelCase` (with no distinction to `private`, `public` or `protected`)
* constants and enum members are `CONSTANT_CASE`
* generic type variables are a single capital letter

Note that with `PascalCase` and `camelCase` the casing of the original words are ignored: 
````
HttpRequest // Correct
HTTPRequest // Incorrect
````

**Comments:** Multline `/** */` (with `*` on every line) comments for JavaDoc, `//` for inline explanation
````
/**
 * My JavaDoc comment
 * that spans multiple lines 
*/

void test() {
    // Comment describing my algorithm
    while (true) {}
}
````

**General:** 
* use `@Override` on every function that you override
* don't ignore exceptions, at least log them even if you're planning to ignore it
* Simple conditional and loop statements: always use curly brackets around conditional statements
````
if (cond) {
    do_something();
}
````