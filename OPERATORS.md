* Operators are used to count or define variables or values.

* All Operators accept variables with matching types:

```DART
var A = 6
var B = 4
A + B
///Returns 10
```
# Arithmetic operators

### Sum +

```DART
5 + 3
///Returns 8
```
### Subtraction -

```DART
5 - 3
///Returns 2
```
### Multiplication *

```DART
5 * 3
///Returns 15
```
### Division /

```DART
5 / 3
///Returns 1.6666666666666667
```

>[!NOTE]
>DART doesnt round up the results by default! Resulting in a FLOAT value. Use `~/` to return as `INT`

**Example:**

```DART
5 ~/ 3
///Returns 2
```
### Modulo %

```DART
5 % 3 
///Returns 2
```

>[!NOTE]
>MODULO returns remainder value when divided by the inputted value. This value is returned as a `INT` full number

**Example:**

```DART
10 % 6
///Returns 4

/// 10 - 6 = 4
```

# Equality and relational operators

### Equal ==

```DART
var a = 1;
print(a) //Returns 1
a == 6;
print(a) //Returns 6
```

### NOT Equal !=

```DART
var a = 5;
print(a != 4);
// Returns true

```

### And &&

```DART
var a = 5;
var b = 5;

if (a == 5 && b == 5) {
   print("True");
   /// Returns True
}

```

### Or ||

```DART
var a = 5;
var b = 5;

if (a == 5 || b == 5) {
   print("True");
   /// Returns True
}

```
### If null ??

>[!NOTE]
> Example sourced from: [dart.dev](https://dart.dev/null-safety/understanding-null-safety)
```DART
// Using null safety:
String checkList(List<Object> list) {
  if (list?.isEmpty ?? false) {
    return 'Got nothing';
  }
  return 'Got something';
}
```