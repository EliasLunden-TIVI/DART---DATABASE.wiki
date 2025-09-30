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
     var input = stdin.readLineSync();
     /// Stores given value to variable: input
}
```

## Typecheck