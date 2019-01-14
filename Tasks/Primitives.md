# Primitives
This section quickly goes over all the primitive synchronization objects provided by the **Tasks** module. They share lots common behavior and conventions, which is indicated at the respective points.

- [Era](#Era)
- [Trigger](#Trigger)
- [Condition](#Condition)
- [Future](#Future)
- [Event](#Event)

## Era
An `Era` is both the simplest and most versatile synchronization primitive in the library. It starts on creation, and can be ended exactly once, at which point all awaiters are unblocked.

### Usage
You can create an `Era` in one of the following ways:

```cs
// New era.
var era = new Era();
// New era which has already ended.
var era = Era.Ended();
```

You can now attempt to end it with `TryEnd`. That method will return `true` only for the first caller that successfuly signalled and ended the `Era`. `End` will throw in any of the possible error conditions that `TryEnd` signals with `false`.

You can also check the state using `HasEnded`.

Awaiting an `Era` means waiting for it to end. If it has already ended when the wait starts, it is immediately completed. Dispose is handled similar to `Condition`.

## Trigger
A `Trigger` is a recurring event.

It is implemented as a sequenc of `Era`s, where each `Era` marks the period between to trigger events ending with the trigger firing.

### Usage
Creating a `Trigger` is simple:

```cs
var trigger = new Trigger();
```

Using a `Trigger` is also straightforward. As long as it is not disposed, there is only one valid operation on it, which is `Fire`. This operation is always valid, and will cause the current trigger period to end and start a new one.

There is no period in between, meaning that no await will be lost. Following a best effort basis, any awaiter is always part of either the current era, or a past one which ends in that instance.

## Condition
A special case of a stateful `Trigger` is a boolean flag. A `Condition` is such a flag, which can be set and reset in a thread-safe manner, and for which the transition to `true` can be awaited.

### Usage
Initialize a new `Condition` in one of the following ways:

```cs
// Starts false.
var cond = new Condition();
var cond = Condition.False();
// Starts true.
var cond = new Condition(true);
var cond = Condition.True();
```

After it has been created, the following operations become awailable:

1. `TrySet` and `Set`

   To set the flag to `true`, use one of these methods. `TrySet` will return `true` if the flag was set, which is guaranteed to happen only for the first caller in a sequence of multiple (concurrent) calls. If the flag was set, or the `Condition` disposed, it will return `false`.

   You can use `TrySet` to implement a standard mutex pattern that supports non-blocking entry testing.

   `Set` is the same as `TrySet`, only that it will throw in any of the `false` conditions.

2. `TryReset` and `Reset`

   Similar to `TrySet` and `Set`, `TryReset` and `Reset` are used to reset the flag to `false`. The same thread-safety and error modes apply.

You can also query the current flag state using `Value` or implicitly casting the `Condition` to boolean.

Awaiting the flag means waiting for `true`. If the flag is already set when the wait starts, the waiting task is immediately completed. If the flag is disposed, then it is immediately faulted. Otherwise, the awaiters are informed of the two state changes.

## Future
A `Future<T>` is an `Era` that also produces a value. It represents a promise of a value existing at some point in time in the future. Futures are a common concept in multithreaded and asynchronous programming.

### Usage
You can create both non-existent and completed futures:

```cs
// Still outstanding future.
var future = new Future<int>();
// Existing future of value 1.
var future = Future.Of(1);
```

Similar to an `Era` you can use `TryPost` and `Post` to complete the promise. The same rules for return values and exceptions apply.

In addition to this, you may also query the value of the future. `TryGet` will return an `Optional<T>` that indicates presence and value of the future value. `Get` will return the value, and fault if it does not exist yet.

You can also check the state using `Exists`.

Awaiting a `Future<T>` means waiting for the value to become available. The result of the await will be the value. If the value already exists when starting the wait, it will be immediately completed. Otherwise the same rules for disposing the `Future<T>` apply as for `Era`.

## Event
To provide listeners with a notice each time a recurring event provides data, the `Event<T>` primitive can be used.

An `Event<T>` is a sequence of `Future<T>`s and organizes concurrent events in a safe but best-effort manner.

### Usage
Creating an `Event<T>` is simple:

```cs
var evt = new Event<int>();
```

After it has been created, it can be fired using `Post(T)`. Each time this happens, all current awaiters are completed and the posted value is returned to them. Again, if the `Event<T>` is disposed, all awaiters are faulted.

Because releasing an awaiter means that it has to re-register to receive the next event, `Event<T>`s should not be used to implement classical event buses. There might be a short time period before the next `await` of the listener in which another event is fired, which will be lost to the listener.