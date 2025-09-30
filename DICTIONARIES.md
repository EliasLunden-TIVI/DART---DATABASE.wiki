## Basics

>[!WARNING]
> This page is work in progress and MAY have wrong or incorrect information

* Similary to `Lists`, `Dictionaries` can contain multiple values

* A majour feature that seperates `Dictionaries` from `Lists` are `Keys` which allow assigning variables to unlocking variables..
 
**EXAMPLE**

``` DART
void main() {
  var numbers = {
    'first': '1',
    'second': '2',
    'fifth': '5',
  };
}
```

## Selection

* A `Key` can be used as a selection term. I:E selecting a specific value from the dictionarry for a PRINT function.

``` DART
void main() {
  var numbers = {
    'first': '1',
    'second': '2',
    'fifth': '5',
  };

  print(numbers['first']); // prints 1
  print(numbers['fifth']); // prints 5 
}
```
* Keys can be used as a value like any other variable. 
* Keys can contain `INT`, `FLOAT`, `STR` And `Bool` values.
* Keys themselves must be in `STR` form!
``` DART
void main() {
  var numbers = {
    'first': 1,
    'second': 2,
    'fifth': 5,
  if (numbers['first'] < 5); {

  print("Bigger than five"); };


} 
 
}
```




