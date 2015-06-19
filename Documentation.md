# Documentation

## Requirements 

### The essential requirements

* Count greatest common divisor
* Be easy to use

### Design requirements

* Somewhere to input (2) integers
* Ability to use this project as library
* Minimal number of steps

***

## Architecture

### Analysis of the greatest common divisors

The _greatest common divisor_, with acronym _gcd_. This binary operation finds out, as it states, the greatest common divisor of those 2 variables x and y. If any of the x or y is equal to 0, then gcd is not defined ([*](http://math.stackexchange.com/a/27720)). If both of x and y is not equal to zero and x and y are integers, then the number 1 is common divisor, but it is the very least.

There are a lot of algorithms to find the gcd, there is a list of most notable algorithms.
* Prime number factorization
* Euclid algorithm
* Binary method

More description of this in Analysis.

## Why choosing Euclid's algorithm?

Euclid's algorithm is fastest of described algorithms as it can skip parts, where others have to work, like dividing multiple times by the same number.

Also Euclid's algorithm is the easiest to understand for human mind (my subjective opinion), so there is less possible fault in code. There are less steps and it is straight forward algorithm.

***

## Technical documentation

The general idea is structured in greatest common divisor API. 

#### Greatest Common Divider API

**Greatest Common Divider**

Endpoint:
`/gcd`

Request parameters:
`{
    x: "<divisor>",
    y : "<divider>"
}`

Response:
`{
    gcd: "<greatest common divisor>"
}`

Invalid parameters:
`{
    "exception": "<exception text>"
`}

More technical documentation in [JavaDoc](https://github.com/Polostor/Greatest-Common-Divisor/tree/master/EuclidAlgorithm/dist/javadoc).