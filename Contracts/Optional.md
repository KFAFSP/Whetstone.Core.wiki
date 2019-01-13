# Optional
*Optional* types are generally provided as language features for explicitly perserving the semantics of a value that can both be present or absent. They serve the purpose of allowing an interface (a method return value, for instance) to explicitly declare an input or output that can also be omitted, without indicating any kind of conventional error.

> In contrast to the *Maybe* types, which are used to indicate an error on absence, *Optional*s are used to indicate that absency is common or to be expected in the general use case.

> Compared to **Java 8**'s `Optional<T>`, the type introduced by this library is an *immutable value type* and can therefore never be `null`, allowing it to be treated and passed around much more carelessly.

## Design
The `Optional<T>` type wraps exactly one value of type `T` or none at all. There are multiple ways to implement this behavior, depending on desired memory footprint and usage.

In **Whetstone.Core**, a `struct` is used, which means that instances cannot be *pattern-matched* like other implementations allow, as there is no inheritance. However, this means that all optionals have a fixed size and are potentially blittable. By storing the value and a flag indicating its presence independently, the concrete type `T` decides the blittable property.

> Instead of storing a field of type `T` holding the value, an array `T[]` might be used instead. This allows the optional to distinguish between a `default` constructed instance, which is always absent, and avoids memory usage on absence at the same time. On the other hand, the heap is used to store and box the object, making `Optional<T>` another reference holder. After extensive testing, we decided against this.

In general, the contents of the `Optional<T>` can be accessed in two ways: *inherently safe* and *potentially throwing*. The former will never throw, regardless of the state of the instance, whilst the latter will throw on absence.

## Usage
The `Optional<T>` type provides many different ways to initialize or obtain, propagate and consume it.

### Initialization
A value of type `Optional<T>` can be initialized in the following ways:

1. `default` initialization
  
   ```cs
   Optional<int> opt = default;
   ```

   By definition, *Optionals* shall help you to prevent errors. It is only natural that the default initialization of `Optional<T>` initializes an absent instance.

2. Static factory
  
   For an absent value, you must use one of the strongly typed factories:

   ```cs
   var absent = Optional<int>.Absent;
   var absent = Optional.Absent<int>();
   ```

   This is required because the type cannot be inferred. You can do the same to get a present optional:

   ```cs
   var one = Optional<int>.Present(1);
   ```

   In this scenario, however, the type can also be easily inferred:

   ```cs
   var one = Optional.Present(1);
   ```

   Although the respective ways are considered equivalent, using the static `Optional` factory class and the methods it provides is considered the canonical way.

3. `implicit` cast

   In scenarios where the `Optional<T>` is assignable, an implicit cast is considerably more terse:

   ```cs
   Optional<int> opt;
   opt = 1;
   ```

### Inferrence
An `Optional<T>` can also be inferred from another value:

1. `If`

   To check a value and propagate it only if it satisfies a condition, use `If`:

   ```cs
   var value = 1;
   var absent = value.If(X => X > 5);
   ```

   If the predicate is matched, the value will be returned as a present `Optional<T>`, otherwise an absent `Optional<T>` is returned.

2. `IfNotNull`

   To shortcut checking for `null`, use `IfNotNull`:

   ```cs
   EventArgs evt = null;
   var absent = evt.IfNotNull();
   ```

   If the value is non-`null`, it will be returned as a present `Optional<T>`, otherwise an absent `Optional<T>` is returned.

3. `IfIs`

   To shortcut performing a safe typecast followed by a `null` check, use `IfIs`:

   ```cs
   object value = "Hello";
   var str = value.IfIs<string>();
   ```

   If the value is an instance of the desired type, it will be returned as a present `Optional<T>`, otherwise an absent `Optional<T>` is returned.

4. `IfAny`

   To safely get the first (or only) value of an `IEnumerable<T>`, use `IfAny`:

   ```cs
   var values = new [] { 1, 3, 9, 7 };
   var absent = values.Where(X => X < 0).IfAny();
   ```

   If the enumeration contains a value, it will be returned. If it is empty, an absent `Optional<T>` is returned.

### Propagation
One of the safest ways to handle an *Optional* is to perform operations on it that propagate absence, or more generally return other *Optional*s. The user may then unpack the value at the latest possible point, and will only have to validate its presence there.

1. `That`

   In scenarios where the validity of a contained value also depends on the value itself, it is desirable to perform a predicate check on it. To be able to add that check in a fluent manner, it can be performed using `That`:

   ```cs
   var opt = Optional.Present(1);
   var absent = opt.That(X => X > 5);
   ```

   If the predicate matches, the `Optional<T>` is propagated, otherwise an absent `Optional<T>` is returned.

2. `Map`

   A more useful conditional propagation happens, when the value is used to produce a different result, which can be achieved using `Map`:

   ```cs
   var opt = Optional.Present(2);
   var four = opt.Map(X => X*2);
   ```

   If the value is present, `Func<T>` will be performed on it, and the result of the map function will be returned as a present `Optional<T>`. If the value was absent, the absent `Optional<T>` will be propagated.

3. `ThatIs`

   A shortcut for performing a safe typecast followed by a `null` check can be achieved by using `ThatIs`:

   ```cs
   Optional<EventArgs> evt;
   evt = new MouseMovedEventArgs(...);
   var mm = evt.ThatIs<MouseMovedEventArgs>();
   ```

   which is the same as:

   ```cs
   var mm = evt.Map(X => X as MouseMovedEventArgs).That(X => X != null);
   ```

   If the value is present, and an instance of the desired type, then it will be returned as a present `Optional<T>`. In all other cases, an absent `Optional<T>` will be returned.

### Unpacking
When the concrete value is eventually needed, it can be unpacked using one of the following ways:

1. `Forward` (no throw)
   
   To allow for conditionally propagating optionals to `Action<T>`s, the `Forward` method can be used:

   ```cs
   var opt = Optional.Absent<int>();
   opt.Forward(X => Console.WriteLine($"Received: {X}."));
    ```

   If the value is present, the `Action<T>` is invoked on the value, otherwise nothing happens.

2. `OrDefault` (no throw)

   When a value is always required, this method substitutes an absent `Optional<T>` with a default.

   ```cs
   var opt = Optional.Absent<int>();
   var zero = opt.OrDefault();
   var one = opt.OrDefault(1);
   ```

   If the value is present, it is returned. Otherwise, the default value is returned, which defaults to `default(T)`.

3. `IsPresent` (no throw)

   When the actual values can be ignored, `IsPresent` will only return the flag that indicates whether the value is present.

4. `Value` (throwing)

   If an absent value cannot be handled, or cannot occur, and there is no useful exception information to provide, getting `Value` will unpack it.

   ```cs
   var opt = Optional.Present(1);
   var one = opt.Value;
   ```

   If the value is present, it is returned. Otherwise, an `InvalidOperationException` is thrown.

5. `explicit` cast (throwing)
   
   When it feels more appropriate, `Value` can also be accessed using an explicit cast.

   ```cs
   var opt = Optional.Present(1);
   var one = (int)opt;
   ```

   The semantics are the same as accessing `Value`.