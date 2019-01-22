# Barrier
In threading, a barrier is a simple synchronization source that coordinates the entry of multiple threads into a specific section. It blocks all threads until the desired number of threads are blocking at the barrier, at which point it releases them all at once.

## Usage
Construct a `Barrier` with the number of threads that are participating:

```cs
var barrier = new Barrier(4);
```

Simply await the barrier to wait until all 4 awaiters are ready.

```cs
await barrier;
```

You can check the number of awaiters that are still required to continue with the `WaitingFor` property. Keep in mind that it never reaches 0, since that will cause the barrier to unblock and return to 4 in this case.

Cancelling the wait will result in you retracting your commitment, meaning that `WaitingFor` will be incremented again.

If the `Barrier` is disposed, all current awaiters are faulted.