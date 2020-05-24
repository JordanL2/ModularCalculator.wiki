Values and the result of expressions can be assigned to variables using assignment operators.

Variable names are case sensitive. They can contain any letter, underscores, and digits, although they cannot begin with a digit.

Examples:

```
a = 123
a_23 = 123
_12b = 123
```

Variables can be referred to in other parts of the statement where they're assigned, as long as the part of the statement where they're assigned is evaluated before the part where they're referred to. For example:

```
# This evaluates to 18
(b=12) + (b / 2)
``