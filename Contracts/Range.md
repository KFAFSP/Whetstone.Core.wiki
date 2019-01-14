# Range
While ranges are generally considered as continuous ranges of integers to use in indexing operations and the like, the **Whetstone.Core** ranges apply to all `System.IComparable<T>` objects. They are used to express ranges of validity, and are not iterable because of the nature of the interface.

## Design
Every `Range<T>` is defined by a lower and an upper bound, accompanied by a set of flags. The flags will be determined upon creation, the `Range<T>` being an *immutable value type*. Ranges can be any combination of left/right inclusive/exclusive, the bounds may be inverted, and they can be empty.

Due to the unenumerable nature of the ranges defined by instances of just `IComparable<T>` it is not always possible to say whether a range contains any elements at all, i.e. there are instances that fit in between the bounds. There are, however, strong criteria for emptiness, i.e. upper is less than lower bound, which are checked.

## Usage
The `Range<T>` type provides many different ways to initialize or obtain, transform and consume it.

### Initialization
A value of type `Range<T>` can be initialized in the following ways:

1. `default` initialization

   ```cs
   Range<int> rg = default;
   ```

   The default initialized range is always empty, and its bounds are initialized to the `default` of the specific type `T`.

2. Static factory

   An empty `Range<T>` can also be obtained like this:

   ```cs
   var empty = Range<int>.Empty;
   ```

   To get a non-empty `Range<T>`, one of the two static factories may be used, one of which has type inferrence.

   ```cs
   // Range [0, 4).
   var rg = Range<int>.Of(0, true, 4, false);
   var rg = Range.Of(0, true, 4, false);
   ```

### Transformation
If a `Range<T>` already exists, and a new one shall be derived from it, one of the following `With` transformations can be used.

1. `WithUpper`
   
   To change the upper bound, `WithUpper` can modify the value, the inclusivenes, or both:

   ```cs
   // Range [0, 4).
   var rg = Range.Of(0, true, 4, false);
   // Range [0, 4].
   rg.WithUpper(true);
   // Range [0, 5).
   rg.WithUpper(5);
   // Range [0, 0].
   rg.WithUpper(0, true);
   ```

2. `WithLower`

   Similar to `WithUpper`, `WithLower` changes the lower bound:

   ```cs
   // Range [0, 4).
   var rg = Range.Of(0, true, 4, false);
   // Range (0, 4).
   rg.WithLower(false);
   // Range [1, 4).
   rg.WithLower(1);
   // Range [4, 4).
   rg.WithLower(4, true);
   ```

3. `Intersect`

   If two `Range<T>` instances are present, they can be intersected to form a new range.

   ```cs
   // Range [0, 4).
   var rg1 = Range.Of(0, true, 4, false);
   // Range (2, 4].
   var rg2 = Range.Of(2, false, 9, false);
   // Range (2, 4).
   Range.Intersect(rg1, rg2);
   ```

   If the actual value of the intersection can be ignored, use `Range.Intersects` instead:

   ```cs
   // Range [0, 4).
   var rg1 = Range.Of(0, true, 4, false);
   // Range [-4, 3).
   var rg2 = Range.Of(-4, true, 3, false);
   // true.
   rg1.Intersects(rg2);
   ```

### Consumption
After a `Range<T>` was obtained, it can be compared to values of type `T` and other ranges.

1. `Lower`, `IncludesLower`, `Upper`, `IncludesUpper`

   These properties can be used to access the defining bounds of the range.

2. `IsEmpty`

   If one of the following strong emptiness criteria is matched:

   1. `Upper` < `Lower`
   2. `Upper` == `Lower` AND (NOT `IncludesUpper` OR NOT `IncludesLower`)

   The range is guaranteed to be empty, and this flag is set. Otherwise, it is false, indicating that the range might not be empty.

3. `CompareWith`

   If a value shall be compared against the range, `CompareWith` enumerates all possible outcomes:

   ```cs
   var rg = Range.Of(0, true, 4, false);
   // -1.
   rg.CompareWith(-1);
   // 0.
   rg.CompareWith(1);
   // 1.
   rg.CompareWith(4);
   ```

   The return values, similar to `System.IComparable<T>.Compare(T)`, indicate the following results:

   Value    | Meaning
   ---      | ---
   -1       | The element is below the lower bound.
   0        | The element is within the range.
   1        | The element is above the upper bound.

4. `Contains`

   If the relation can be ignored, and only inclusion shall be tested, `Contains` can be used:

   ```cs
   var rg = Range.Of(0, true, 4, false);
   // true.
   rg.Contains(3);
   // false.
   rg.Contains(Range.Of(0, true, 4, true));
   ```