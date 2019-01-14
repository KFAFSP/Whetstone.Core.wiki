# WeakOrdering
Objects of a type that implements `IComparable<T>` are generally considered comparable, even when the respective operands are not overloaded. In contexts where `T` is a generic type argument, this would not be helpful anyway, since oeprators cannot be constraints for type arguments.

In this particular case, another problem arises, where the implementation might prefer to enforce neither the `struct` nor the `class` constraint. In this case, `T` might refer to a value or reference type. To avoid unncessary boxing in the former case, only interface methods may be used.

The static `WeakOrdering` class helps with the problem of comparing such instances of a generic type `T`. It relies on the definitions in `System.IComparable<T>`, which dictate that a value of `null` is always considered smaller than any other value apart from itself. Building from that, it performs safe comparisons that are free of boxing, regardless of `T` or operand `null`ity.

## Methods

Method                  | Function
---                     | ---
`Compare(T, T)`         | Perform a safe comparison.
`Max(T, T)`             | Get the maximum of the two operands (left bias).
`Max(params T[])`       | Get the maximum of all operands (left bias).
`Max(IEnumerable<T>)`   | Get the maximum in the enumeration (left bias).
`MaxIndex(params T[])`  | Get the index of the maximum of the operands (left bias).
`Min(T, T)`             | Get the minimum of the two operands (left bias).
`Min(params T[])`       | Get the minimum of all operands (left bias).
`Min(IEnumerable<T>)`   | Get the minimum in the enumeration (left bias).
`MinIndex(params T[])`  | Get the index of the minimum of the operands (left bias).