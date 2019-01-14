# Require
The static `Require` class is used to perform contract validation. Its job is to make argument checking more terse (even more terse than throw expressions allow) and uniform.

Generally, each method will validate a single property of the argument passed in. If the property is violated, an appropriate `ArgumentException` or subtype is thrown. If the property is matched, the value is returned. This allows the checks to be used in place of expressions.

All methods are `DebuggerHidden`, and therefore will never be stepped into by the debugger. In addition to that, this will also prevent them from being recorded in the stack trace of the exceptions that they throw, making them equivalent to performing the check at the call site in every possible way.

## Methods

Method                  | Check | Exception(s)
---                     | --- | ---
`Is<T>`                 | param `is` T | `ArgumentNullException`, `ArgumentException`
`IsConstrainedBy<T>`    | param `is` T OR (T is ref-type AND param == `null`) | `ArgumentNullException`, `ArgumentException`
`NotNegative`           | param >= 0 | `ArgumentOutOfRangeException`
`NotNull`               | param !0 null | `ArgumentNullException`
`Positive`              | param > 0 | `ArgumentOutOfRangeException`