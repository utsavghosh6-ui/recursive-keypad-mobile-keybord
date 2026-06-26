# Recursive Keypad Mobile Keyboard Combinations

## Overview

This project is a Java implementation of the classic Mobile Keypad Combination problem using Recursion. Given a sequence of digits, the program generates all possible character combinations based on the mapping of digits to letters on a mobile keypad.

## Features

* Recursive solution implementation
* Generates all possible keypad combinations
* Simple and beginner-friendly code
* Demonstrates recursion and backtracking concepts
* Well-structured and easy to understand

## Keypad Mapping

| Digit | Characters |
| ----- | ---------- |
| 0     | .          |
| 1     | abc        |
| 2     | def        |
| 3     | ghi        |
| 4     | jkl        |
| 5     | mno        |
| 6     | pqrs       |
| 7     | tu         |
| 8     | vwx        |
| 9     | yz         |

## Example

### Input

```java
String str = "23";
```

### Output

```text
dg
dh
di
eg
eh
ei
fg
fh
fi
```

## How It Works

1. Read a digit from the input string.
2. Find the corresponding characters from the keypad mapping.
3. For each character:

   * Add it to the current combination.
   * Recursively process the next digit.
4. When all digits are processed, print the generated combination.

## Technologies Used

* Java
* Recursion
* Backtracking

## Learning Objectives

This project helps in understanding:

* Recursive function calls
* Base cases in recursion
* Backtracking concepts
* String manipulation
* Problem-solving using recursion

## Project Structure

```text
recursive-keypad-mobile-keyboard/
│
├── keyBord.java
└── README.md
```

## Author

Utsav Ghosh

## License

This project is open-source and available for learning and educational purposes.
