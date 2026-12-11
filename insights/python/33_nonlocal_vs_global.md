## Interview angle

"Write a closure-based counter" is a common small exercise, and forgetting `nonlocal` is the single most
common way candidates fail it live — they write `count += 1` inside the inner function, hit
`UnboundLocalError`, and have to reason through *why* on the spot. That live debugging moment is often more
informative than getting it right the first time.

## Industry practice

Closures with `nonlocal` state show up in decorator implementations (tracking call counts, caching, rate
limiting) and callback factories. Attaching custom attributes to a function object via its `__dict__` is
rarer and mostly seen in framework/library internals (marking a function as a registered handler, storing
CLI-command metadata) — a real but niche technique, not something application code reaches for routinely.
