## Basics

* Variables (VAR) are used to store values and data. 

* Variables can be assigned any of these `Datatypes`

|Name|Short|Use|
|---|---|---|
|INTEGER|INT|Whole-Numbers|
|FLOAT|FLOAT|Decimal-Numbers|
|STRING|STR|ASCII letters|
|BOOLEAN|BOOL## |TRUE / FALSE|
|LIST|LIST|LIST [1, 2, 3 ...]|
|MAP |MAP|KEYED LIST|
|NULL|NULL|None / Nothing|

## Definitions

* To define a variable use the following method:

``` DART
var variablename = value;

```

* At this point ANY applicable value of any datatype can be inserted into the variable

``` DART
var variablename = "TEST Variable";
/// Stored as STR: TEST variable

```

* An variable doesn't need to be defined instantly. A variable can be prewarmed, I:E leaving it blank for later use.

``` DART
var variablename;

```

## Usage

* This is an example in a program

``` DART 


main() {
     var fruit = "apple";
     print(fruit);
     /// Prints: apple
}

```

* Variables can also be used in calculations and be used to define other variables.

``` DART 


main() {
     var firstnumber = 2;
     var secondnumber = 5;
     var sum = firstnumber + secondnumber;

     print(sum)
     /// Prints: 5
}
