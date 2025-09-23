## Basics

* `Dart` has shared `syntax` elements with `Python` and `C#`serving as a combination of the two.
* A `Dart` interper is reccomended to detect errors in code. A dart interper can be installed into `VS`, `VS Code` or ran trough a web interper such as [Dartpad](https://dartpad.dev/)

## Code Placement

* Lines of your program should be placed inside the `Main() {}` area, specifically inside the brackets.

**EXAMPLE**

```DART 

/// imports here

main() {/// Main code here}

///main() should be stated befire defining other functions

myFunction() {///Function code here}

```


## Line Closure

* ALL lines of code MUST be ended with a semicolon `;` or curlybrackets `{}`

* A semicolon `;` is reserved for capping off different statements

**EXAMPLE**

```DART

main() {
        var A = 7;
        Print(A);
}

```

* Brackets `{}` are reserved for holding a `functions` code

**EXAMPLE**

```DART

main() {
        var A = 7;
        if (A == 7) {print("A is 7")}
}

```