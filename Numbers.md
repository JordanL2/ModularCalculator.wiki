## Decimal

Decimal numbers can have decimal points, and be negative.

Examples:

```
123
123.45
-123
```

## Non-decimal

Numbers in bases other than 10 are supported. All non-decimal numbers can also contain a decimal point and be prefixed with a `-` to make them negative. The `-` precedes the base-specific prefix.

### Binary

Binary numbers are prefixed with `0b`.

Examples:

```
0b10101
0b101.01
-0b10101
```

### Octal

Octal numbers are prefixed with `0o`.

Examples:

```
0o177
0o23.77
-0o12.007
```

### Hexadecimal

Hexadecimal numbers are prefixed with `0x`. Digits can be upper or lower case.

Examples:

```
0x1F
0x1f
0xaF
```

### Other bases

Numbers of any base from 2 to 36 are possible, with the syntax: `<base>Z<number>`. The 'z' is case insensitive.

Examples:

```
12z36
36Z1Z
-36Z1z.5
```

## E notation

Scientific E notation numbers are supported.

Examples:

```
1.234e12
5.12E19
```