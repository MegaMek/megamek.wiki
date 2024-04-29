# MegaMek Unit Test Environment: JUnit and Mockito

Unit tests operate by running small parts of the code base as if they were in the production environment and asserting that the result matches some criteria.
This requires:
1. a suitable environmental setup appropriate to the function or code under test;
2. a method of determining that the result matches expectations.

The MegaMek project uses [JUnit](https://en.wikipedia.org/wiki/JUnit) and [Mockito](https://en.wikipedia.org/wiki/Mockito) to accomplish this.

### JUnit

"JUnit is a test automation framework for the Java programming language. JUnit is often used for unit testing, and is one of the xUnit frameworks."

In MegaMek testing, JUnit provides overall unit test framework, as well the assert functionality that validates output against expected results.  Some keywords and concepts from JUnit include:

- `@Test`: JUnit annotation indicating a function that the JUnit framework will run.
- `@BeforeAll`: JUnit annotation indicating a setup function that must run before _any_ tests or other setup is run.  Requires `public static` function.
- `@BeforeEach`: JUnit annotation indicating a setup function that must run before each test.  Often used to create the test environment or prerequisites.
- `@TempDir`: JUnit annotation defining an on-disk test directory that JUnit must create prior to tests running, and clean up afterward.  Useful for file operation tests.
- `assertTrue(boolean)`: a test function that throws a special exception if the provided boolean value is not `true`.
- `assertFalse(boolean)`: likewise, asserts if the provided boolean value is not `false`.
- `assertEquals(<expected>, <actual>)`: throws if the actual value (the result) does not match the expected value (the requirement).

At a minimum, a JUnit unit test will make use of `@Test` and one or more `assert*` functions.


# Simple Unit Tests

(WIP)

# Mocks

(WIP)

# Spying

(WIP)

# Coding For Unit Testing

(WIP)

## Writing Unit Test-compatible Code

(WIP)

### Dependency Injection

(WIP)

### Refactoring Existing Code

(WIP)

## Simplifying Unit Tests

(WIP)

### Helper Functions

(WIP)

### Reducing Boilerplate

(WIP)

# Examples

(WIP)

## Simple Examples

(WIP)

## Examples From Our Tests

(WIP)

# More Information

[About Unit Tests](https://github.com/MegaMek/megamek/wiki/About-Unit-Tests)

[Running Unit Tests](https://github.com/MegaMek/megamek/wiki/Running-Unit-Tests)