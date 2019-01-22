# Turnstile
A `Turnstile` represents a virtual turnstile that separates awaiters. You can use it to limit access to a region one task at a time, similar to a [`Queue`](Queue), but controlled manually.

The two classes are very similar, but here, each time an awaiter shall be released, `Turn` must be called.

## Usage
You can create a `Turnstile` using standard `new` construction.

You can check whether there are awaiters using `HasWaiting`.

When calling `Turn`, the return value indicates whether an awaiter was actually released.

Awaiting a `Turnstile` means waiting for your turn. If you are at the head of the internal queue, and `Turn` is called, you will be unblocked and your successor moves to the head of the queue. Waiting can also be canceled at any point, in which case you cede your turn to your successor.