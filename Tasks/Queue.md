# Queue
A `Queue` represents a virtual queue of awaiters. It is, in essence, a standard mutex implementation.

Regard to `Lock` to see why a mutex is not quite the same as a **C#** `lock` statement.

## Usage
Creating a `Queue` is simple:

```cs
// Empty queue.
var queue = new Queue();
```

You can check the status of the queue using `IsEmpty`.

Awaiting a `Queue` means waiting for your turn. As soon as you reach the head, which may be immediately if the queue is empty, the await will return. When you want to indicate that you finished your turn, the returned `SynchronizationHandle` must be disposde. This will move the successor to the head of the queue. Waiting can also be canceled at any point, in which case you cede your turn to your successor.