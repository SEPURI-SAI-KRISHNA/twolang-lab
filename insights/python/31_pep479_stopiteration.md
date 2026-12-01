## Interview angle

A niche but revealing question for anyone claiming deep Python knowledge: "what happens if a `StopIteration`
gets raised inside a generator body?" Most working Python developers have never hit this directly, so a
correct answer (it becomes a `RuntimeError`, by design, since PEP 479) is a strong signal of having actually
read language-change proposals, not just the day-to-day API surface.

## Industry practice

This mostly matters as a debugging aid rather than something anyone codes around deliberately — the whole
point of PEP 479 was converting a silent, hard-to-notice bug (a generator that quietly truncates instead of
crashing) into a loud, obvious one. In practice it surfaces most often when a generator calls `next()` on
another iterator and forgets to handle its exhaustion explicitly, which the `RuntimeError` now catches
immediately instead of producing mysteriously short output three functions away.
