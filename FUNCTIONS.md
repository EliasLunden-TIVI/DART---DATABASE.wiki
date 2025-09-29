## Creation

* A `Function` can be created by the following formula:

```DART

FunctionName(Parametres) {Code Content}

```

```DART 
Main() {} //Note that MAIN IS a function. Its just called automatically.


MyFunction() {print("Pineapple-applepen")} //A function is named, given Parametres and given content to run

```

## Calling

* To call a function type the name and definitions of the function inside `main`

```DART

Main() {MyFunction} 


MyFunction() {print("Pineapple-Applepen")} 

/// Returns Pineapple-Applepen
```

## Parametres

* Parametres are given values to a `Function` that is uses to complete its contents

```DART

void main() {
  myFunction("Banana!"); // Gives the value to the function
}

void myFunction(fruit) {
  print(fruit);
}

```
* Note that parametres can be assigned datatypes, such as `INT`, `FLOAT` and  `STR`.

``` DART
void main() {
  myFunction("Banana!"); // Gives the value to the function
}

void myFunction(String fruit) {
  print(fruit);
}

/// Returns Banana!
```

``` DART
void main() {
  myFunction(5); // Gives the value to the function
}

void myFunction(Integer number) {
  print(number / 2);
}

/// Returns 3
```
>[!WARNING]
> This subject has not been tested by me, take this with a grain ton of salt.
``` DART
void main() {
  myFunction(5); // Gives the value to the function
}

void myFunction(Float number) {
  print(number / 2);
}

/// Returns 2.5
```