# Awaitable
To simplify some of the glue required to provide canonical awaitable objects, the `IAwaitable` and `IAwaitable<T>` interfaces are defined. Each of them requires an `WaitAsync(CancellationToken)` method that returns a `Task` (or `Task<T>` in the latter case) to be present.

From this interface, the extensions provided in `AwaitableExtensions` add a few often-used shortcuts and convenience features.

## Conventions
Generally, all classes in this module implement one of the awaitable interfaces.

All of them agree on a common behavior standard:

1. Cancelable

   All of the awaitable tasks must provide support for cancelation.

2. Disposable

   All awaitable objects shall also be `Disposable`, and disposing them shall fault all awaiters. This allows the user to safely terminate a tree of dependent tasks on an ending condition by using exceptions.

## Usage
Let `MyAwaitable` be an `IAwaitable<int>` implementor.

```cs
var myAwaitable = new MyAwaitable();

await myAwaitable.WaitAsync(CancellationToken.None);
```

In addition to the above, it will now also support the following:

```cs
// Implicitly uncancelable.
await myAwaitable.WaitAsync();
// Cancellable synchronous await.
var i = myAwaitable.Wait(myToken);
// Synchronous wait.
var i = myAwaitable.Wait();

// Implicit asynchronous waiting.
var i = await myAwaitable;
```

Keep in mind that `IAwaitable` and `IAwaitable<T>` make no restrictions about the semantics of awaiting on them, and that this might incur potential problems and deadlocks related to UI threading (see the `ConfigureAwait(false)` problem). It is up to the user to know what operations are valid at which point in time and in what execution context.