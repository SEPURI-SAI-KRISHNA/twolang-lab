## Interview angle

"How do you enforce that subclasses implement a specific method?" is a common API-design question, and
`ABC`/`@abstractmethod` is the correct, enforced answer — versus a `NotImplementedError` raised manually
inside a base method, which only fails at call time, not at instantiation time. Knowing the difference (fail
fast at construction vs. fail late at first use) is the real signal.

## Industry practice

ABCs are the standard way to define plugin-style interfaces and enforce a contract across a codebase with
multiple implementers — a base `Storage` class with `save`/`load` as abstract methods, implemented by
`S3Storage`, `LocalStorage`, etc. `__subclasshook__`-based virtual subclassing is rarer in application code
but foundational to how the standard library's `collections.abc` protocols (`Iterable`, `Sized`,
`Hashable`) recognize arbitrary objects — which is why `isinstance(x, Iterable)` works on objects that never
explicitly inherited from anything.
