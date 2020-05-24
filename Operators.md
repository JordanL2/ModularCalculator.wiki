## Syntax

Operators take one or more operands (inputs), which are placed next to the operand, usually one on each side. The order of the operands and their position relative to the operators usually matters. It's possible for an operator to take more than one operand, and for symbols to separate operands.

## Operand types

Operators usually require a certain type for each operand, but it will try to interpret an operand as the type it requires. For example, if the string '123' is provided for a numerical operand, it will be interpreted as the number 123. This works for numbers in any format, for example the string '0b10101' will be interpreted as the binary number 10101. On the other hand if a string operand is required, the number 123 will be interpreted as the string '123'.