## Interview angle

"How would you type-check a function that accepts anything with a `.read()` method, without forcing every
caller to inherit from a specific base class?" is exactly the problem `Protocol` solves, and it's a great
question for gauging whether someone's used Python's type system beyond basic annotations — `Protocol` is
newer and less universally known than ABCs.

## Industry practice

`Protocol` is the idiomatic choice for typing third-party or standard-library objects you don't control and
can't retroactively make inherit from your ABC — file-like objects, anything with `__len__`, callback
signatures. It's increasingly common in codebases that take type checking seriously (mypy/pyright in CI),
specifically because it lets you type against *behavior* rather than requiring an inheritance relationship
that may not be possible to establish.
