Arrays are constructed with square brackets, with a list of values inside it, separated by commas. For example, this contains the values 1 to 5:

```
[1, 2, 3, 4, 5]
```

The `..` operator can be used in an array definition to make a range of numbers. For example, this creates the same list as in the previous example:

```
[1 .. 5]
```

The `step` keyword can be used to change the difference between each value in a range. For example, this creates an array with all the even numbers between 2 and 10:

```
[2 .. 10 step 2]
```

Ranges can be used multiple times in an array definition along with individual elements separated by commas, for example:

```
# This contains: 1, 2, 3, 4, 5, 9, 10, 12, 14, 16
[1 .. 5, 9, 10 .. 16]
```

## Usage with operations

Some functions, for example statistical functions, take array type operands. In this case, using an array operand works like any other operand.

```
# This outputs 15
sum([1, 2, 3, 4, 5])
```

However, if an operation doesn't require an operand to be an array type, and you provide an array, then the operation will be executed once for each element in the array, and the operation will output an array with all of the results. This works for all operations, including operators. For example:

```
# This outputs: [1, 5, 8]
round([1.2, 4.7, 8.3])

# This outputs: [4, 9, 16]
[2, 3, 4] ^ 2
```