# Primitives
This section quickly goes over all the primitive synchronization objects provided by the **Tasks** module. They adhere to the rules laid out in [Awaitable](Awaitable) as they all implement the respective interfaces.

The following primitives are available:
- [Era](#Era)
- [Trigger](#Trigger)
- [Condition](#Condition)
- [Future](#Future)
- [Event](#Event)

## Era
An `Era` is both the simplest and most versatile synchronization primitive in the library. It represents an era of time, which starts with the creation of the object. An `Era` can be ended exactly once.

If the modeled `Era` coincides with the production of a value, consider using [`Future<T>`](#Future) instead.

### Usage
You can create an `Era` in one of the following ways:

```cs
// New era.
var era = new Era();
// New era which has already ended.
var era = Era.Ended();
```

After the `Era` is created, it can be ended by using `TryEnd`. This method will attempt to end the era and signal all awaiters. If the `Era` had already ended or is disposed, `false` is returned. This method is thread-safe and guaranteed to return `true` only once.

If the `Era` is not supposed to be contested, or contention is grounds for an error, `End` can also be used. In each scenario where `TryEnd` would have returned `false`, `End` will throw an appropriate exception.

You can check the current state of the `Era` using `HasEnded`. This value will never return to `false` once it has reached `true` once.

### Awaiting
Awaiting an `Era` means waiting for it to end. If the `Era` has already ended at the start of the wait, the operation completes immediately. If the `Era` is disposed before it ends, all awaiters will be faulted. The wait can be canceled without any side effects.

## Trigger
An event that may repeatedly fire can be represented using a `Trigger`. A trigger is completely stateless, and only propagates the firing of the associated event to all awaiters.

If the modeled event coincides with the production of a value, i.e. some event data, consider using [`Event<T>`](#Event) instead.

### Usage
You can create a `Trigger` using standard `new` construction.

Using a `Trigger` is also straightforward. As long as it is not disposed, there is only one valid operation on it, which is `Fire`. This operation is always valid, and will cause the current trigger era to end and start a new one immediately.

A `Trigger` is implemented as a sequence of [`Era`](#Era)s. There is no dead-time between trigger firings, and any concurrent sequence of `Fire` and `WaitAsync` is valid. While every awaiter is guaranteed to be able to be released by some `Fire` event, there exists no guarantee on whether that is the last or next event if the wait happens during `Fire`.

### Awaiting
Awaiting a `Trigger` means waiting for the next `Fire` event. Waiting will usually block (except in the rare case of concurrent `Fire`) as it waits for the current trigger era to end. If the `Trigger` is disposed, all awaiters will be faulted. The wait can be canceled without any side effects.

## Future
A `Future<T>` is an [`Era`](#Era) that also produces a value. As a common concept in asynchronous programming, it represents a promise of a value becoming available at some point in the future.

### Usage
You can create both non-existent and completed futures:

```cs
// Still outstanding future.
var future = new Future<int>();
// Existing future of value 1.
var future = Future.Of(1);
```

Virtually the same way [`Era`](#Era) is used, `Future<T>` provides the renamed `TryPost` and `Post` events. They behave exactly the same as `TryEnd` and `End`, but they also require the value that shall be produced.

The `Future<T>` is obviously also stateful, and you can query its stat using `Exists`. The same rules apply as for `HasEnded`.

However, the you may also query the value of the future. Again, there is an inherently safe and a throwing way to do this. `TryGet` will return an `Optional<T>` that is either absent when the future does not exist, or present with the value if it does. `Get` will return the value directly, but throw an appropriate exception if it does not exist.

### Awaiting
Awaiting a `Future<T>` means waiting for the value to become available. The result of the await will be the value. If the value already exists when starting the wait, it will be immediately completed. In all other ways, it behaves the same way as awaiting an [`Era`](#Era).

## Event
An `Event<T>` is a [`Trigger`](#Trigger) that also produces a value.

### Usage
You can create an `Event<T>` using standard `new` construction.

`Event<T>`s behave virtually the same as [`Trigger`](#Trigger)s with the sole difference of the added values. They are also stateless, meaning that the values only come into play with the renamed `Post` method. Otherwise the same as `Fire`, it broadcasts the value to all awaiters it releases and then starts the next future.

An `Event<T>` is implemented as a sequence of [`Future<T>`](#Future)s. There is no dead-time between trigger firings, and any concurrent sequence of `Post` and `WaitAsync` is valid. While every awaiter is guaranteed to be able to be released by some `Post` event, there exists no guarantee on whether that is the last or next event if the wait happens during `Post`.

### Awaiting
Awaiting an `Event<T>` means waiting for the next `Post` event. Waiting will usually block (except in the rare case of concurrent `Post`) as it waits for the current event future to end. If the `Event<T>` is disposed, all awaiters will be faulted. The wait can be canceled without any side effects.

## Condition
A `Condition` is a special case of a stateful [`Trigger`](#Trigger) that is an awaitable boolean flag. Only the `true` state can be awaited, but the manipulation of the flag state is always thread-safe.

### Usage
You can create a `Condition` in one of the following ways:

```cs
// Starts false.
var cond = new Condition();
var cond = Condition.False();
// Starts true.
var cond = new Condition(true);
var cond = Condition.True();
```

After the `Condition` is created, the flag can be queried and manipulated. To get its current state, either use `Value` or the implicit conversion to `bool`. To write it, either use the set or reset family of methods.

`TrySet` will attempt to set the flag to `true`. If the `Condition` is already `true` or disposed, it will return `false`. Otherwise, only the first caller to begin the call will successfully flip the flag to `true`, and get the method result of `true`. All other concurrent callers will get `false`. If you do not expect contention or that would be grounds for an error, use `Set` instead. `Set` will throw an appropriate exception when `TrySet` would have returned `false`.

Analogous to set family, `TryReset` and `Reset` perform the reset to `false` with otherwise the same semantics.

### Awaiting
Awaiting a `Condition` means waiting for the flag to be `true`. If it is already set at the start of the wait, it will be completed immediately. Otherwise, waiting will block until the flag is set elsewhere. If the `Condition` is disposed in the reset state, all awaiters will be faulted. The wait can be canceled without any side effects.