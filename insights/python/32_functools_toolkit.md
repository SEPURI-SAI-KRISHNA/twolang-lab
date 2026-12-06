## Interview angle

`lru_cache` is a favorite "optimize this recursive function" interview exercise — turning an exponential
naive Fibonacci into a linear one with a single decorator is a satisfying, teachable moment. `singledispatch`
is a good "does Java/C++ background leak into how you think about Python" question, since it's the closest
Python gets to real method overloading, and knowing it exists (rather than writing a chain of `isinstance`
checks) is a positive signal.

## Industry practice

`lru_cache`/`cache` are genuinely common in real code — memoizing expensive pure functions (parsing,
computed config, API response caching within a request) is one of the highest-value-for-effort
optimizations available. `partial` shows up constantly in callback-heavy code (GUI event handlers, `functools`
-based configuration) to pre-bind arguments without writing a wrapper lambda. `singledispatch` is rarer in
practice — used deliberately in libraries that need to branch cleanly on argument type without a growing
`if isinstance` chain.
