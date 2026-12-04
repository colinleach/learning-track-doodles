# About

True or false values are represented by the `Boolean` class.
It contains the two values `true` and `false`.

```groovy
groovy> true
true
groovy> false
false
groovy> true.getClass()
class java.lang.Boolean
```

Boolean variables can be declared with `def`, relying on type inference by the compiler.
To be more explicit, use a `Boolean` declaration, which makes your intention clearer to other programmers.

```groovy
groovy> Boolean isTrue = true
true
```

There are three Boolean operators:

```groovy
groovy> true && false  // and
false
groovy> true || false  // or
true
groovy> !true         // not
false
groovy> true && !false
true
```

Groovy has a concept of "truthiness", and some other values will be treated as `true` or `false` within Boolean expressions.
This will be explored in later concepts, but we can use strings for a quick illustration.

```groovy
groovy> true && ''  // empty string evaluates as false
false
groovy> true && 'x' // non-empty strings evaluate as true
true
```

## Operator precedence

In more complex expressions with multiple Boolean operators, `!` has highest precedence, then `&&`, then `||`.
This is vital knowledge for someone writing the compiler.

In general, parentheses are your friend when coding, and especially when reading unfamiliar code.
Wise programmers err on the side of making intentions explicit.

## Short-circuit evaluation

Does the expression `true || x` depend on the value of `x`?

Groovy evaluates Boolean expressions from left to right, and stops when it has an unambiguous result.

For example, `true || x` must be `true`, regardless of `x`, so `x` is not evaluated.
Similarly, `false && y` is `false`, with no need to evaluate `y`.

Conversely, `true && x` is `true` *only if* `x` is `true`, so `x` must be evaluated.

Similarly, if we chain multiple operators:

```groovy
groovy> true && false && something_else
false
```

Because `true && false` must be `false`, the `something_else` is unimportant and is ignored by the compiler.

In this case, `something_else` did not exist as a variable, but including it in this context gave no error.
