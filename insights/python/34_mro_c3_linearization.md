## Interview angle

A senior-level question: "what's the MRO for a diamond inheritance pattern, and why does `super()` work
correctly instead of calling a shared ancestor twice?" Most candidates can explain single inheritance
`super()` fine; explaining *why* C3 linearization prevents the classic diamond-inheritance double-call
problem (well-known in languages without it) is a much stronger signal of real depth.

## Industry practice

Deep multiple inheritance hierarchies are rare in application code — most Python style guides steer toward
composition or single inheritance with mixins — but **cooperative multiple inheritance via mixins** is a
real, common pattern (Django class-based views, for instance, lean on it heavily). Understanding MRO is
essential for correctly ordering mixins: get the order wrong and `super()` calls resolve in an unexpected
sequence, a genuinely confusing bug class specific to mixin-heavy codebases.
