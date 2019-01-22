# Lock
The most commonly used and widely known synchronization source is the lock. It provides a mutex, a mutually exclusive access to a critical section.

The `Lock` implements this using the same semantics as the language feature `lock`, which is implemented using the `Monitor`. This is an important distinction - it means that this particular `Lock` is also re-entrant.

## Reentrancy
A typical mutex will allow access to one thread at a time by limiting the number of entries to 1. A re-entrant lock, however, will allow access to one thread at a time by ensuring no entries from different threads happen at the same time, and that the entries and exits are balanced.

In effect, this means that a re-entrant lock can be used in recursive functions, or any other subroutines within the same thread that acquire it, without having to manage the multiple entries manually. As such, the `Lock` is an asynchronous drop-in replacement for the `lock` statement.

## Usage
After the lock has been created, you need to apply the standard [`SynchronizationSource`](SynchronizationSource) pattern:

```cs
var lck = new Lock();

using (await lck)
{
    using (await lck)
    {
        ...
    }
}
```

You are allowed to nest lock entries in a single task context as many times as you like, assuming that the number of re-entries does not exceed `long.MaxValue`.

`IsAcquired` can be used to check whether the lock is currently acquired by someone. `IsAcquiredHere` is a safe way to check whether the next call to `WaitAsync` will be re-entering.

Awaiting a `Lock` means waiting for your turn to enter it. Once you want to leave it again, the `SynchronizationHandle` must be disposed. It is possible to cancel waiting for the lock, in which case you cede your turn to your successor.