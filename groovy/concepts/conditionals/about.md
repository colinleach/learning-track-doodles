# About

## Comparison operators

There are few surprises here for users of most other programming languages.

```groovy
groovy> x == 1   // equality (by value)
true
groovy> x == 2
false
groovy> x != 2  // not equals
true
groovy> x > 1   // greater than
false
groovy> x >= 1  // greater than or equal
true
groovy> x < 1   // less than
false
groovy> x <= 1  // less than or equal
true
```

As we will explore in a later Concept, there are some subtle incompatibilities with Java.
Groovy tests equality by value (not by reference), so `1 == 1.0` is `true` in Groovy, but `false` in Java.

## Branching with `if`

## The ternary operator

## The Elvis operator

