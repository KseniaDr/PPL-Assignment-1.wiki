## Part 1: Theoretical Questions
1. Explain the following programming paradigms:
* Imperative 
* Procedural 
* Functional \
How does the procedural paradigm improve over the imperative paradigm? \
How does the functional paradigm improve over the procedural paradigm? 
2. Write the most specific types for the following expressions: 
* (x, y) => x.some(y)
*  x => x.reduce((acc, cur) => acc + cur, 0)
* (x, y) => x ? y[0] : y[1] 
3. Explain the concept of “abstraction barriers”.

## Part 2: Fun with TypeScript

## Part 3: A Fistful of Monads
The Result< T > monad (used to deal with computations that may fail) and the Optional< T > monad (used when a computation might not yield a value).
We are going to get very familiar with the Result< T > monad in our interpreters’ code, so to get up and running with using it and getting to know its constructors and its bind function, we will convert a function that throws an error to a function that uses Result< T >.

* Write a generic pure function findResult which takes a predicate and an array, and returns an
Ok of the first element that the predicate returns true for, or a Failure if no such element exists. 
* Only using bind, write a function returnSquaredIfFoundEven_v2 that uses findResult to return
an Ok of the first even value squared, or a Failure if no even numbers exist. 
* Only using either, write a function returnSquaredIfFoundEven_v3 that uses findResult to
return the first even value squared, or a −1 if no even numbers exist.