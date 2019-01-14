# Disposable
The `System.IDisposable` interface provides an important mechanic that is integrated into many language features of the **C#** language, including `using` and `foreach`. Microsoft provides a standard for canonically implementing this interface, and an analysis to check against it.

The `Disposable` base class is intended to be used for resource-style objects, where inheriting from it is not prevented by other design constraints. It relieves the derived class of correctly implementing the `IDisposable` interface, and provides some methods to work with it.

## Design
Any `IDisposable` is supposed to use a protected `Dispose(bool)` method to perform the disposal actions on both voluntary dispose and finalization. `Disposable` already implements this pattern, but already also adds some state awareness to it.

* It prevents multi-`Dispose`

   Multiple calls to `Dispose` are safe. Only the first call will perform the dispose action, all subsequent calls have no effect.

* It drops finalization when possible

   When an object was voluntarily disposed, all of its disposable members should be disposed as well in addition to all unmanaged resources. Therefore, the finalizer should become trivial. `Disposable` prevents the execution of the class finalizer after `Dispose` was called.

* It tracks the state

   Using the `IsDisposed` property, users of the object can check if it is disposed. Using `ThrowIfDisposed`, the object itself can throw the canonic `ObjectDisposedException` should its state be invalid. Also, `AssertNotDisposed` may be used in contexts where the state is considered invariant.

## Usage
To use this class, simply inherit from it and override the `Dispose(bool)` method. If it is not overriden, the dispose action will be empty, and only the state tracking is provided.

For more details about the functionality and expected exception behavior of this class and its method, see the documentation.