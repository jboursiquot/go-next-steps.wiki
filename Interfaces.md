Let's see how interfaces allow you to create flexible and more testable programs.

## Writing More Testable Code

Go's interface type is one of its most powerful concepts and something you'll want to become familiar with right away as it is leveraged extensively in production-grade code. In the following exercise, you'll retrofit your program from the last section to work with interfaces.

## Exercise 1

:one: Create two new single-method interfaces, Uppercaser and Lowercaser, that specify an Upper method and a Lower method respectively. 

:two: Next, define a custom type that implements these interfaces implicitly. You may copy and use the functions from the Testing section's Exercise 3 but you'll need to add a receiver to each function to turn them into methods.

:three: Finally, write a test that expects to work with a type which implements the Uppercaser and Lowercaser types.

### Objectives

1. Learn to create an interface type.
2. Learn to implicitly implement the functionality of an interface.
3. Leverage interfaces during testing.

### What you need to know

- Read the following [entry](https://gobyexample.com/interfaces) from Go by Example
- Read ["Interfaces"](https://tour.golang.org/methods/9) from the Go Tour
- Read ["Interfaces are implemented implicitly"](https://tour.golang.org/methods/10) from the Go Tour

> :bulb: The single-method interface is a powerful concept in Go. Though not required or enforced, when appropriate, it is often more advantageous to define multiple single-method interfaces than it is to have one large, multi-method interface. Check out [this video](https://www.youtube.com/watch?v=F4wUrj6pmSI) for a deeper appreciation for interfaces.

## Summary

In this section you learned about interfaces which not only help you write more testable code but are also an important aspect of everyday Go programming.