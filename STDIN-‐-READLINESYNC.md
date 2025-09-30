## Basics

* STDIN.readLineSync is used to query information from users and store them into a `Variable`.

* The function accepts all datatypes, including `STR`, `INT`, `FLOAT`.

>[!WARNING]
> Im unsure if STDIN.readLineSync CAN accept `Bool`, `List` and `Dictionary` types.

* If no other `Input mode` is avaivable, the function will request information from the user trough the `Command Field` 

**EXAMPLE**

``` DART
import 'dart:io';

main() {
     var input = STDIN.readLineSync();
     /// Stores given value to variable: input
}
```

## Typecheck

* Without specifications the function selects the best avavaible type for the inputted value.
* If the inputted value doesnt match the requested type the function will automatically convert it to the specified `datatype` if possible.

| Input | Datatype | Output |
|---|---|---|
|Hello world!|STR|Hello world!|
|"5426"|STR|"5426"|
|67|INT|67|
|3,141|INT|3|
|3.141|FLOAT|3.141|

>[!NOTE]
> I am unsure if datatypes like `Boolean` or other types like `Lists` and `Dictionaries` can be set as the target. I:E would inputting "True" in STR convert it to true `bool`?


* To save the inputted value as a certain type READLINESYNC needs `Datatype`.`Parse`.

**EXAMPLE** 
``` DART
import 'dart:io';

var numero = INT.parse(STDIN.readLineSync()!)
/// Saves inputted value in INT datatype
```