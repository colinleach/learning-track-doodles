# About

Groovy is part of the family of languages designed to run on the Java Virtual Machine (JVM).
Related language tracks on Exercism include Java, Scala and Clojure.

As such, the programming style is object-oriented, and typically requires you to define classes.

Groovy is designed to balance two objectives:

- Fully interoperable with Java, to the extent that most valid Java code is also valid Groovy code.
- Much of Java's syntax is optional in Groovy, allowing code to be written in a terse, uncluttered style: perhaps closer to Python that to early versions of Java.


## Comments

Groovy supports both single-line and multi-line comments.

```groovy
// a single-line comment

def x = 42 // the rest of the line is ignored

/*
    A multi-line comment
    continues...
*/
```

A special type of multi-line comment starts with `/**` and defines a groovyDoc.
These will be covered later in the syllabus.

## Variables and assignment

Groovy is dynamically typed _by default_, though you can override this.

Specifying the type of a variable is generally optional.

Declare a dynamically-typed variable with `def`.

```groovy
groovy> def x = 2
2
groovy> x *= 3
6
groovy> def y = "my variable"
my variable
```

~~~~exercism/note
Example code with a `groovy>` prompt is run in the `groovysh` REPL.

More general multi-line code can be conveniently run in the `groovyConsole` iterative console.
~~~~

## Constants

TODO : something about final

## Arithmetic operators

Basic arithmetic works much the same as in most programming languages.
Groovy is rare among JVM languages in having a proper exponentiation operator (similar to Python's).

```groovy
groovy> 1 + 2  // addition
3
groovy> 1 - 2 // subtraction
-1
groovy> 2 * 3  // multiplication
6
groovy> 8 / 4  // division (but be careful)
2
groovy> 2 ** 3  // exponentiation
8
```

Integer division has some subtleties, and will be covered more thoroughly in a later Concept.

## Methods

Methods are added inside a class, in standard OOP fashion.

Like variables, types are optional and a method can be defined with the `def` keyword.

```groovy
class Demo {

    def mulAdd(x, y, z) {
        x * y + z
    }

    def answer() {
        42
    }

}
```

In the above example, method arguments are comma-separated inside parentheses.

The method body is enclosed in braces `{ }`, as in many languages descended from C.

The final value in a method is returned by default.

The `return` keyword is optional, and can be used at any point within the method.

It is simple for methods to call other methods within the same class.
For example, we could add another method to the `Demo` class, above.

```groovy
    def anotherMethod() {
        mulAdd(1, 2, 3)
    }
```

In _some_ circumstances, the parentheses can be omitted from a method call.
We will not do this in example code, and do not recommend it for student code at this stage of the syllabus.

A later Concept will explain calling methods from other classes.

## Naming conventions

Names can start with a letter, $ or underscore.
_Starting_ with a number is not allowed, but numbers are acceptable in other parts of the name.

The [manual][ref-identifiers] specifies rules for which Unicode characters can be used in names.
Throughout this syllabus, we will mostly just use the ASCII characterset for simplicity.

Variable and method names use camelCase.
Class names use PascalCase.

```groovy
class MyClass {

    def myFirstMethod(x) {
        x ** 2
    }
    
}
```

Indentation is ignored by the compiler, but conventionally uses 4 spaces at each level.
