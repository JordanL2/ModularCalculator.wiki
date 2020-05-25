## Two-operand operators

Most operators take two operands (inputs). The syntax is:

```
<operand 1><operator symbol><operand 2>
```

Whitespace is permitted between the operands and operator. The operator symbol can be multiple characters. If it only contains letters, then there must be a non-word character immediately after the symbol. For example:

```
# This is fine
(true)and(true)

# This is not
(true)andtrue
```