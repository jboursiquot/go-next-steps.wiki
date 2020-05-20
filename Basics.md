Our journey begins with setting up a project that we can use to review some basics, including constants vs variables, executable entry point (i.e. func main()), declarations and assignments, scope, imports, packages (library vs executable), standard library vs external dependencies, and more.

On this page:

* [Getting Started](#getting-started)
* [Looking Up Documentation](#looking-up-documentation)
* [Libraries vs Executables](#libraries-vs-executables)
* [Language Basics](#language-basics)

## Getting Started

We'll use the following exercise as a warm-up and to ensure our local development environment is good to go.

This _should_ feel like a review of some basics. If you're struggling here, let the instructor know so that he can spend a little more time on topics that feel a little unclear to you.

### Exercise 1: Hello Gopher

#### Action Steps

:one: In your terminal, create a new project folder where your Go code will live (e.g. `hellogopher`).

> We will typically store our projects in a folder structure like $HOME/go/github.com/username/project throughout this training.

:two: Add a `main.go` file to your project and type the following code listing into it.

> If you're still new to Go, resist the urge to copy-paste this code. It's best to type in the code to get used to writing Go code.

```go
package main

import (
	"fmt"
)

const state = "Maryland"

var name string

func main() {

	name = "<your name>"
	from := `<where you're from>`
	var n int
	
	fmt.Printf("Hello, fellow %s Gophers!\n", state)
	fmt.Printf("My name is %s and I'm from %s.\n", name, from)
	fmt.Printf("By the time %d o'clock comes around, we'll know how to code in Go!\\n", n)
	fmt.Println("Let's get started!")
}

```

:three: Build and/or run the program.

```
$ go build && ./hellogopher
```

> `go build` produces an executable that you can run locally. Want to learn about cross-platform builds? Go [here](https://github.com/golang/go/wiki/WindowsCrossCompiling).

Or

```
$ go run main.go
```

> `go run` builds, executes, then discards of the build artifact after execution.

:four: After typing in this code and running it as is, take the following steps:

1. Set <your name> to your name.
2. Set <where you're from> to some city/state.
3. Noticed how the output of the program said 0 o'clock? Fix that by setting the variable n to an integer (e.g. 4 or 5).
4. Noticed the "\n" right before "Let's get started!"? Fix that escaped newline character.
5. Attempt to assign a new value to state. What happens and why do you think that is?
6. Run the program again and let's discuss the various concepts in Go introduced here.

### Instructor-led discussions:

- Constants vs variables
- Executable entry point (i.e. func main())
- Declarations and assignments
- Scope
- Imports (dependencies)
- Packages (library vs executable)
- Using imports (e.g. fmt)
- Standard library vs external dependencies

## Looking up documentation

Looking up package documentation is something you'll be doing often. [pkg.go.dev](https://pkg.go.dev/) has become the official place to discover packages and their documentation. You'll find both standard library and community packages indexed.

Other documentation sites you may come across:

- [golang.org/doc](https://golang.org/doc/) (Good general starting point)
- [golang.org/pkg](https://golang.org/pkg/) (Standard Library)
- [godoc.org](https://godoc.org/) (Somewhat deprecated in favor of pkg.go.dev)

> You may see the instructor pull up documentation using a tool called [Dash](https://kapeli.com/dash) and that's a handy way to have documentation at the ready.

## Libraries vs Executables

There are two kinds of Go projects you create:

1. those meant to be built and executed as we saw in the exercise above
2. those meant to be imported and used within your executables as we saw with the fmt package being imported into our program

You will undoubtedly find yourself creating a lot of packages for use across projects. Let's get some practice creating them.

### Exercise 2: Create a Library

In this exercise, we'll create a package that is meant to be used as a library rather than an executable.

#### Action Steps

:one: Create a Go package named `stringutils` that exposes two behaviors: `Upper` and `Lower`. You may keep the package simple by leveraging an existing standard library package to do the heavy lifting.

:two: Make use of your new package `stringutils` in the `hellogopher` program from Exercise 1.

#### Success Criteria

1. Successfully import your `stringutils` (e.g. `github.com/username/stringutils`) package into your `hellogopher` project.
2. Successfully call on your package's behavior to perform an uppercase or lowercase of some string (e.g. `stringutils.Upper("some string")`).

Example output:

```
$ go run main.go
...
My name is JOHNNY and I'm from Haiti.
...
```

Feel free to use your own name and location here :wink:.

## Language Basics

Let's now familiarize ourselves with the basic types and constructs that Go offers.

### Go Proverbs

The set of exercises in this section of the course will make use of a set of sayings (proverbs) that we in the community take to heart when working with Go. These proverbs originate from a [conference talk](https://www.youtube.com/watch?v=PAAkCSZUG1c) given by one of the creators of the language, Rob Pike.

```
Don't communicate by sharing memory, share memory by communicating.
Concurrency is not parallelism.
Channels orchestrate; mutexes serialize.
The bigger the interface, the weaker the abstraction.
Make the zero value useful.
interface{} says nothing.
Gofmt's style is no one's favorite, yet gofmt is everyone's favorite.
A little copying is better than a little dependency.
Syscall must always be guarded with build tags.
Cgo must always be guarded with build tags.
Cgo is not Go.
With the unsafe package there are no guarantees.
Clear is better than clever.
Reflection is never clear.
Errors are values.
Don't just check errors, handle them gracefully.
Design the architecture, name the components, document the details.
Documentation is for users.
Don't panic.
```

> :bulb: Treat the whole set of proverbs as a single newline-delimited raw string literal and store it in a constant before you start working with it. See [spec](https://golang.org/ref/spec#String_literals) for more on string literals in Go.

### Exercise 3

Given the newline-delimited proverbs string, count the number of words that appear on each line.

#### What you need to know

- [Values](https://gobyexample.com/values)
- [Variables](https://gobyexample.com/variables)
- [Constants](https://gobyexample.com/constants)
- [For](https://gobyexample.com/for)
- [If/Else](https://gobyexample.com/if-else)
- [Switch](https://gobyexample.com/switch)
- [Arrays](https://gobyexample.com/arrays)
- [Slices](https://gobyexample.com/slices)
- [Range](https://gobyexample.com/range)

> :bookmark: You will also find [Strings, bytes, and runes](https://blog.golang.org/strings) blog useful for understanding how Go treats strings.

#### Success Criteria

Your program output should look like the following:

```
1. Don't communicate by sharing memory, share memory by communicating. (WC: 9)
2. Concurrency is not parallelism. (WC: 4)
3. Channels orchestrate; mutexes serialize. (WC: 4)
4. The bigger the interface, the weaker the abstraction. (WC: 8)
5. Make the zero value useful. (WC: 5)
6. interface{} says nothing. (WC: 3)
7. Gofmt's style is no one's favorite, yet gofmt is everyone's favorite. (WC: 11)
8. A little copying is better than a little dependency. (WC: 9)
9. Syscall must always be guarded with build tags. (WC: 8)
10. Cgo must always be guarded with build tags. (WC: 8)
11. Cgo is not Go. (WC: 4)
12. With the unsafe package there are no guarantees. (WC: 8)
13. Clear is better than clever. (WC: 5)
14. Reflection is never clear. (WC: 4)
15. Errors are values. (WC: 3)
16. Don't just check errors, handle them gracefully. (WC: 7)
17. Design the architecture, name the components, document the details. (WC: 9)
18. Documentation is for users. (WC: 4)
19. Don't panic. (WC: 2)
```

> :bulb: Use the `strings` package and find the appropriate function that helps you split your lines into words.

### Exercise 4

In this exercise your task is to work with our original set of proverbs once more to count the occurrence of each character per line. You will need to make use of several of the concepts you've learned about so far, including variables, values, for and range, slices, and now maps and functions.

#### What you need to know

- [Maps](https://gobyexample.com/maps)
- [Functions](https://gobyexample.com/functions)
- [Multiple Return Values](https://gobyexample.com/multiple-return-values)

#### Success Criteria

Your program's output should look _similar_ to the following:

```
Don't communicate by sharing memory, share memory by communicating.
'y'=4, 'b'=2, 'n'=5, '''=1, ' '=8, 'i'=4, 's'=2, 'r'=4, ','=1, 'o'=5, 't'=3, 'c'=4, 'm'=8, 'u'=2, 'a'=4, 'e'=4, 'h'=2, 'D'=1, '.'=1, 'g'=2,

Concurrency is not parallelism.
'r'=3, 's'=2, 'y'=1, 'i'=2, 'm'=1, 'o'=2, 'u'=1, 'e'=2, 't'=1, 'p'=1, 'a'=2, '.'=1, 'C'=1, 'c'=2, ' '=3, 'n'=3, 'l'=3,

Channels orchestrate; mutexes serialize.
's'=4, 'r'=3, 'c'=1, 'x'=1, 'z'=1, '.'=1, 'i'=2, 'C'=1, 'a'=3, ' '=3, 'o'=1, 't'=3, ';'=1, 'm'=1, 'h'=2, 'n'=2, 'e'=7, 'l'=2, 'u'=1,

The bigger the interface, the weaker the abstraction.
't'=6, 's'=1, 'o'=1, '.'=1, 'h'=4, 'i'=3, 'g'=2, 'w'=1, 'e'=9, 'c'=2, ','=1, 'r'=4, 'n'=2, 'f'=1, 'a'=4, 'k'=1, 'T'=1, ' '=7, 'b'=2,

Make the zero value useful.
'M'=1, 'a'=2, 't'=1, 'v'=1, 'u'=3, 's'=1, 'h'=1, 'l'=2, 'f'=1, 'k'=1, 'o'=1, 'e'=5, ' '=4, 'z'=1, 'r'=1, '.'=1,

interface{} says nothing.
'i'=2, 'g'=1, ' '=2, 'y'=1, 'r'=1, 'c'=1, '{'=1, 's'=2, 'h'=1, 'n'=3, 'e'=2, 'a'=2, 'o'=1, '.'=1, 't'=2, 'f'=1, '}'=1,

Gofmt's style is no one's favorite, yet gofmt is everyone's favorite.
's'=6, 'e'=8, 'n'=3, ','=1, 'g'=1, 'f'=4, 'o'=7, ' '=10, 'i'=4, 'a'=2, 'G'=1, 'y'=3, 't'=6, '''=3, 'l'=1, 'v'=3, 'r'=3, '.'=1, 'm'=2,

A little copying is better than a little dependency.
'A'=1, 'o'=1, 'p'=2, 'a'=2, '.'=1, 'e'=7, 'c'=2, 'y'=2, 'n'=4, 'h'=1, 'd'=2, ' '=8, 't'=7, 'g'=1, 'b'=1, 'r'=1, 'l'=4, 'i'=4, 's'=1,

Syscall must always be guarded with build tags.
'S'=1, 'a'=5, 'u'=3, 'l'=4, 'e'=2, 'g'=2, 'd'=3, 'y'=2, 's'=4, ' '=7, 'w'=2, 'b'=2, 'i'=2, 'h'=1, '.'=1, 'c'=1, 'm'=1, 't'=3, 'r'=1,

Cgo must always be guarded with build tags.
'e'=2, 'd'=3, 'a'=4, 'w'=2, 'm'=1, 'u'=3, 'b'=2, 'i'=2, 'C'=1, ' '=7, 'r'=1, 'h'=1, '.'=1, 's'=3, 'l'=2, 't'=3, 'y'=1, 'g'=3, 'o'=1,

Cgo is not Go.
'g'=1, 'i'=1, 'n'=1, 'G'=1, '.'=1, 'C'=1, 'o'=3, ' '=3, 's'=1, 't'=1,

With the unsafe package there are no guarantees.
'o'=1, 'i'=1, 't'=4, 'e'=8, 'n'=3, 'g'=2, 'W'=1, 'h'=3, ' '=7, 's'=2, 'r'=3, 'u'=2, 'a'=6, 'p'=1, '.'=1, 'f'=1, 'c'=1, 'k'=1,

Clear is better than clever.
'i'=1, 'h'=1, 'n'=1, 'c'=1, 'e'=5, 'a'=2, 's'=1, 'b'=1, '.'=1, 'C'=1, 'l'=2, 't'=3, 'v'=1, 'r'=3, ' '=4,

Reflection is never clear.
'R'=1, 'l'=2, 'o'=1, ' '=3, 'r'=2, 'f'=1, 'c'=2, 't'=1, 'n'=2, 'i'=2, 's'=1, 'v'=1, 'a'=1, 'e'=5, '.'=1,

Errors are values.
'E'=1, 'r'=4, 'o'=1, 'e'=2, 'v'=1, 'u'=1, 's'=2, ' '=2, 'a'=2, 'l'=1, '.'=1,

Don't just check errors, handle them gracefully.
'y'=1, 'o'=2, 'e'=5, 'g'=1, 'm'=1, 'n'=2, 'j'=1, 'r'=4, 's'=2, 'c'=3, 'k'=1, 'a'=2, 'l'=3, 'D'=1, '''=1, 'u'=2, 'f'=1, '.'=1, ','=1, 'd'=1, 't'=3, ' '=6, 'h'=3,

Design the architecture, name the components, document the details.
'r'=2, 'm'=3, 'p'=1, '.'=1, 'g'=1, 'h'=4, 's'=3, 't'=8, 'u'=2, 'D'=1, 'e'=10, 'a'=3, 'd'=2, 'l'=1, 'i'=3, ' '=8, ','=2, 'o'=3, 'n'=5, 'c'=4,

Documentation is for users.
'f'=1, '.'=1, 'D'=1, 't'=2, ' '=3, 'c'=1, 's'=3, 'o'=3, 'n'=2, 'a'=1, 'i'=2, 'r'=2, 'u'=2, 'm'=1, 'e'=2,

Don't panic.
'o'=1, 't'=1, 'i'=1, '.'=1, 'D'=1, '''=1, ' '=1, 'p'=1, 'a'=1, 'c'=1, 'n'=2,
```

:thinking_face: If you used a map to help you solve this problem, can you think of why the order of the characters might differ each time you run the program? 

> :bookmark: Check out [Go maps in action](https://blog.golang.org/maps).

### Exercise 5

In this exercise, you will build on what you've done in the previous exercise but this time, you will read your initial set of data (the proverbs) from a file.

#### What you need to know

- [Errors](https://gobyexample.com/errors)
- [Reading Files](https://gobyexample.com/reading-files)

> :bookmark: You will find the Go Tour useful to understand [type conversions](https://tour.golang.org/basics/13) and [type assertions](https://tour.golang.org/methods/15) in Go.

**Action Steps**

:one: Copy the proverbs into a file in your project directory called proverbs.txt next to your main.go file.

:two: Modify your program (or a copy of it) to read the initial string containing the proverbs from a file instead. 

#### Success Criteria

1. Your program should make use of a standard library package to read the file.
2. Always handle your errors. If reading the file fails, you should stop execution of the program with an error message.
3. Reading a file's content yields a slice of bytes ([]byte). If you're working with strings, you may need to make a type conversion.
4. Your program's output should be the exact same as the previous exercise.

> :bulb: Most of your program will not change. Use the standard library to find the means of reading a file (in whole, to keep things simple for now), and using that content to do what you were doing before.

## Summary

In this section, we covered the following:

- The Go toolchain's run and build commands
- How to look up Go package documentation
- The difference between library code and executable code
- Reviewed some of the building blocks of Go programming

Now that we are a little more comfortable with some of the fundamentals, let's make use of this knowledge while building some command line tools in the next section.