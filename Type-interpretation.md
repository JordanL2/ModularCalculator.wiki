An operation usually require a certain type for each input, but it will try to interpret an input as the type it requires. For example, if the string '123' is provided for a numerical input, it will be interpreted as the number 123. This works for numbers in any format, for example the string '0b10101' will be interpreted as the binary number 10101. On the other hand if a string input is required, the number 123 will be interpreted as the string '123'.

| Required | Provided | Result |
| --- | --- | --- |
| Number | Number |  |
| Number | Boolean |  |
| Number | String |  |
| Boolean | Number |  |
| Boolean | Boolean |  |
| Boolean | String |  |
| String | Number |  |
| String | Boolean |  |
| String | String |  |
| Date | Number |  |
| Date | Boolean |  |
| Date | String |  |
