# Optional
*Result* types are used to avoid using exceptions in scenarios where they are common, or their handling using `try`/`catch` would be inconvenient. They are, in essence, *Optional*s, but absent values always indicate a contained error.

## Design
The `Result<T>` type wraps exactly one value of type `T` or an `Exception`. A `Result` drops the associated value, and either indicates *OK* or wraps an `Exception`.

In **Whetstone.Core**, a `struct` is used to implement both, which means that instances cannot be *pattern-matched* like other implementations allow, as there is no inheritance. However, this means that all results have a fixed size and are potentially blittable. By storing the value and a reference to the exception independently, the concrete type `T` decides the blittable property.

## Usage
The `Result<T>` and `Result` types provide many different ways to initialize, propagate and consume it.

### Initialization
A value of type `Result<T>` or `Result` can be initialized in the following ways:

1. `default` initialization
  
   ```cs
   Result<int> res = default;
   Result res = default;
   ```

   By definition, *Results* shall help you to prevent errors. It is only natural that the default initialization results in erroneous instances. As no exception is provided, a unique but constant default exception is used.

2. Static factory
  
   For an erroneous result, you must use one of the strongly typed factories:

   ```cs
   var err = Result<int>.Fail(new Exception());
   var err = Result.Fail<int>(new Exception());
   ```

   This is required because the type cannot be inferred. You can do the same to get a successful result:

   ```cs
   var one = Result<int>.Ok(1);
   var ok = Result.Ok();
   ```

   In this scenario, however, the type can also be easily inferred:

   ```cs
   var one = Result.Ok(1);
   ```

   Although the respective ways are considered equivalent, using the static factory methods provided by `Result` is considered the canonical way.

3. `implicit` cast

   In scenarios where the result is assignable, an implicit cast is considerably more terse:

   ```cs
   Result<int> err = new Exception();
   Result ok = true;
   ```

   Both successful and erroneous results can be initialized this way. Keep in mind though, that `null` is not a valid exception, `false` is not a valid untyped result and that, depending on `T`, these conversions may be ambiguous.

### Propagation
One of the safest ways to handle a *Result* is to perform operations on it that propagate errors, or more generally return other *Result*s. The user may then unpack the value at the latest possible point, and will only have to deal with an error there.

1. `AndThen`

   If a successful result shall be followed by another action, use `AndThen`:

   ```cs
   var res = Result.Ok(1);
   var err = res.AndThen(X => throw new Exception());
   var one = res.AndThen(X => X*2);
   ```

   If the result is successful, the continuation will be invoked on its value, and the result of which is propagated (if any). Otherwise, the erroneous result is propagated.

2. `AndThenTry`

   As an extension of `AndThen`, `AndThenTry` will also capture any exception thrown by the continuation:

   ```cs
   var res = Result.Fail(new InvalidOperationException());
   // Will contain InvalidOperationException:
   var err = res.AndThenTry(X => throw new Exception());
   var res = Result.Ok();
   // Will contain ArgumentException:
   var err = res.AndThenTry(X => throw new ArgumentException());
   ```

   The same rules as `AndThen` apply, except that if the continuation is invoked and throws, that exception will be wrapped and returned as an erroneous result.

### Unpacking
When the concrete result is eventually needed, it can be unpacked using one of the following ways:

1. `IsSuccess` (no throw)

   If neither the value nor the error are of interest, use `IsSuccess` to get a flag indicating whether the result indicates a success.

2. `Error` (no throw)

   To get an `Optional<T>` that contains the error, use `Error`:

   ```cs
   var ok = Result.Ok(1);
   var absent = ok.Error;
   ```

   If the result is erroneous, a present `Optional<T>` wrapping the error will be returned. Otherwise, an absent `Optional<T>` is returned.

3. `OnSuccess` (no throw)

   To conditionally execute code on success, use `OnSuccess`:

   ```cs
   var conv = Result.Ok("1").AndThenTry(X => int.Parse(X));
   conv.OnSuccess(X => Console.WriteLine($"Parsed: {X}."));
   ```

   Only if the result is successful, the action is invoked. Otherwise nothing happens.

4. `OnError` (no throw)

   To conditionally execute code on error, use `OnError`:

   ```cs
   var conv = Result.Ok("a").AndThenTry(X => int.Parse(X));
   conv.OnError(X => Console.WriteLine("Parsing error."));
   conv.OnError<FormatException>(X => Console.WriteLine("Not a number."));
   ```

   Only if the result is erroneous (and the error matches the optional exception type), the action is invoked. Otherwise nothing happens.

5. `implicit` cast to `bool` (no throw)

   When it feels more appropriate, `IsSuccess` can also be accessed using an implicit cast.

   ```cs
   var ok = Result.Ok(1);
   if (ok)
   {
       return ok.Value;
   }
   ```

   The semantics are the same as accessing `IsSuccess`.

6. `Value` (throwing)

   The value of a successful `Result<T>` can be accessed using `Value`:

   ```cs
   var res = Result.Present(1);
   var one = res.Value;
   ```

   If the result is successful, the value is returned. Otherwise, the contained exception is thrown.

7. `ThrowIfError` (throwing)

   If the value is ignored, but the result must be successful, `ThrowIfError` can be called:

   ```cs
   var res = Result.Fail(new ArgumentException());
   // Throws ArgumentException:
   res.ThrowIfError();
   ```

   If the result is erroneous, the contained exception is thrown. Otherwise nothing happens.

8. `explicit` cast (throwing)
   
   When it feels more appropriate, `Value` can also be accessed using an explicit cast.

   ```cs
   var res = Result.Present(1);
   var one = (int)res;
   ```

   The semantics are the same as accessing `Value`.