This section introduces testing in Go, which, unsurprisingly, is very much like writing any other kind of Go code.

In this section you’ll learn how to…‌

- use the testing package
- use table-driven tests for multiple scenarios under the same test
- do setup/teardown for each test

## The `testing` package

Go's standard library comes equipped with all you need to test your programs, mainly through the testing package. Let's start with the simplest example of this section.

```go
package main

import "testing"

func TestTruth(t *testing.T) {
	if true != true {
		t.Error("expected true to be true")
	}
}
```

```
ok  	github.com/jboursiquot/go-next-steps/testing	0.009s	coverage: 0.0% of statements
Success: Tests passed.
```

The output you see above is from running `go test` inside of the folder where the test is located. The following is an example directory listing containing go files and matching test files:

```
.
├── somefile.go
├── somefile_test.go
├── main.go
```

In the listing above, `somefile.go` contains some form of logic while by convention, `somefile_test.go` contains the code that tests the functionality in somefile.go. Regardless of how you name the file, as long as it ends with `_test.go`, the Go toolchain (`go test`) will treat it as a test file and include it in test runs.

## Exercise 1: Using the `testing` package

For this exercise, we'll reach back to the library we created during the [Getting Started](https://github.com/jboursiquot/go-next-steps/wiki/Getting-Started) section and write tests for the `stringutils` package. Here's the set of functions again:

```go
package stringutils

import "strings"

// Upper returns the uppercase of the given string argument.
func Upper(s string) string {
	return strings.ToUpper(s)
}

// Lower returns the lowercase of the given string argument.
func Lower(s string) string {
	return strings.ToLower(s)
}
```

### Objectives

1. Create an appropriately-named file for this package (Hint: it needs to end with _test.go).
2. Write a test for each function in the package.
3. Use the `go` toolchain on the command line to run the tests and see the results.

### What you need to know

- Read the testing package's [Overview](https://golang.org/pkg/testing/)
- [Testing](https://gobyexample.com/testing)

## Table-Driven Tests

When you have multiple scenarios you'd like to verify within the same test ideally, you can use a technique called "table-driven tests."

## Exercise 2: Using table-driven testing

Modify your solution to Exercise 1 to test at least a couple of different scenarios in each of your tests.

### Objectives
1. Use a "table" of scenarios to test multiple cases within each test.
2. Understand and make use of sub-tests.

## Setup/Teardown

You may be used to setups and teardowns before and after each test from other languages and frameworks. Go has support for this concept through its TestMain function from the testing package.

Here's how it looks:

```go
func TestMain(m *testing.M) {
	// setup	
	code := m.Run()	
	// teardown	os.Exit(code)
}
```

The idea is to perform any setup you need before calling on `m.Run()` and performing any teardowns after it. In the snippet above, we capture and pass an exit code to `os.Exit`. 

> We terminate the test run (and programs in general) with a zero (0) to indicate success or a non-zero for failure. Go [here](https://en.wikipedia.org/wiki/Exit_status) if you'd like to know more about exit code/status.

## Exercise 3: Using setup/teardown

Modify your solution to Exercise 2 to add a TestMain function. In it, you can setup your test "table" for use within the other test functions and avoid repeating yourself.

### What you need to know

- Read the following section of the documentation page on the testing package.

## Summary

In this section you learned how to use the testing package to test your Go code. You picked up some efficiency tricks with table-driven tests and learned how to do setup/teardown for each test.