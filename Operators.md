#Operators
##Void Operators
Void operators take no arguments: `[op]`.
 - `d`: Toggle debug mode.

##SA operators (Single-Argument)
SA operators pop the top of the stack and use it as an argument: `[arg][op]`
 - `a`: Absolute value. Takes: `double` or `int`.
 - `c`: Convert to character.
 - `d`: Convert to double.
 - `e`: Evaluate string. Takes: `string`.
 - `i`: Convert to integer.
 - `o`: Output.
 - `p`: Output (with trailing newline). [Shorter version of `oNo`]
 - `s`: Convert to string.

##DA operators (Double-Argument)
DA operators pop the top two elements of the stack and use them as arguments: `[arg1][arg2][op]`
 - `w`: While loop. Takes: `block, block`. (Do `arg2` while `arg1` is true).
 - `b`: Base conversion. Takes: `int, int` or `double, int`. (Convert `arg1` to base `arg2`).