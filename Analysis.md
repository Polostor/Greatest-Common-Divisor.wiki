# Analysis

## Requirements

### The problem statement

People need to count greatest common divisor, for their purposes, but it is time-consuming and hard to be faultless counting it in hand.

### The essential requirements

* Count greatest common divisor
* Be easy to use

### Design requirements

* Somewhere to input (2) integers
* Ability to use this project as library
* Minimal number of steps

***

## Analysis of the binary operations

There are a lot of binary operations, there is eg. addition, multiplication or division. Every binary operation needs 2 values and returns some outcome. Lets call those values which come into the operation as variables x and y and as outcome variable z, which is returned. From those examples addition will do z = x+y, multiplication will do z = x*y and division will do z = x/y. 

Those examples show simple, but essential binary operations, but there are more complex binary operations. Those complex binary operations build on the essential ones. The complex binary operations are eg. remainder, least common multiplier and greatest common divisor. Those examples will probably look like for remainder like z = x%y, for least common multiplier like z = lcm(x,y) and for greatest common divisor like z = gcd(x,y).

### Analysis of the greatest common divisors

The _greatest common divisor_, with acronym _gcd_. This binary operation finds out, as it states, the greatest common divisor of those 2 variables x and y. If any of the x or y is equal to 0, then gcd is not defined ([*](http://math.stackexchange.com/a/27720)). If both of x and y is not equal to zero and x and y are integers, then the number 1 is common divisor, but it is the very least.

There are a lot of algorithms to find the gcd, there is a list of most notable algorithms.
* Prime number factorization
* Euclid algorithm
* Binary method

There is description of these algorithms.

#### Prime number factorization

This algorithm finds the greatest common divisor by dividing each of the variables to number 1 using prime numbers. Prime numbers are numbers that are divisible by only 2 numbers, by 1 and itself. 

This algorithm can be done by creating list of prime numbers that divide each variable and then compared to each other, or trying to divide as much the numbers as possible from least prime number iterating until the numbers are equal to one.

Well implemented algorithms are faster then O((1+e)^n) for all positive integers e. [[link](https://en.wikipedia.org/wiki/Integer_factorization)]
 
#### Euclid's algorithm

This algorithm uses the fact, that remainder of the division of two numbers is the same number, in respect to modulo. 

This algorithm is done by iterating of division of 2 variables, where is variable x and y, which are given, and after first step there is r = x%y, then x is set to be y and y to be r. As soon as r is equal zero the newly set x is the gcd and y is 0.

Worst case is if numbers are Fibonacci numbers F(n+2) and F(n+1) and it is O(n). [[link](https://en.wikipedia.org/wiki/Euclidean_algorithm)]

#### Binary method

This algorithm works with 3 variables. It has the x and y and variable d. Variable d is set to be zero at the start of algorithm as it counts the number of divisions by 2 of both variables, x and y, at once. 

If both variables x and y are the same, it accepts x as the result. If both variables x and y are even, then algorithm divides both by 2 and adds 1 to d. If one is divisible by 2 and second is not, than the one is divided by 2, but it skips the part of adding 1 to d. If both variables are odd, algorithm again compares if they are same. If they are not the same the algorithm uses the same fact as Euclid's algorithm. The algorithm subtracts the smaller variable from the greater variable.

Binary method, although it outperforms Euclid's algorithm, has the same asymptotic performance O(n), but it is much more complex. [[link](https://en.wikipedia.org/wiki/Binary_GCD_algorithm)]

## Conclusion

The algorithm to implement is Euclidean. Euclid's algorithm and Binary GCD algorithm are, by the means of asymptotic performance, the best of described algorithms. Both have O(n).

Also Euclid's algorithm is simpler, therefore less complex, to understand for human mind. There are less steps and it is more straight forward algorithm then Binary GCD. This implies, that there will be less mistakes in code. [[link](https://en.wikipedia.org/wiki/Binary_GCD_algorithm#Efficiency)]