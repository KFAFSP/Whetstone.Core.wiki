# Quota
The `Quota` can be used to limit the number of tasks that can enter a monitored region. It tracks the number of active tasks, and lets those which would exceed it place reservations in an internal [`Queue`](Queue).

The `Quota` is a [`SynchronizationSource`](SynchronizationSource) that tracks both entry and exit to its monitored region. It is very similar to a semaphore, but the quota cannot be changed after construction, and the *up* and *down* operations must always remain balanced.

## Usage
To create a `Quota`, you need to supply the maximum number of concurrent tasks that are allowed to enter the monitored section:

```cs
// Up to 4 Tasks may enter concurrently.
var quota = new Quota(4L);
```

You can always check the number of tasks that are currently in the section using `Active`.

Awaiting a `Quota` means waiting for available quota to enter the section. Once you want to leave it again, the `SynchronizationHandle` must be disposed. In case the quota is exceeded when you try to enter, you will place a reservation instead, and wait on it. The reservation can be canceled at any point in time, in which case you cede your turn to your successor.

The `Balance` property can be used to check the balance between available quota and reservations. It starts at the initial quota and is lowered by entered tasks and active reservations. It increases again when tasks leave the region or cede their reservations. If it is negative or zero, waiting will block.