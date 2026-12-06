## Interview angle

A quick "how current is your Java" check (16+) — candidates who still reflexively write `instanceof` followed
by a separate cast on the next line aren't necessarily wrong, but noticing the redundancy and reaching for
the pattern-matching form shows they're writing idiomatic modern Java, not just Java that happens to compile.

## Industry practice

This is now the default style for type-checking-then-using a value in any codebase on Java 16+ — replacing
the `instanceof` + explicit cast pattern almost entirely, since it's strictly less code with strictly less
room for a mismatched cast type. It composes especially well with sealed types and pattern-matching
`switch`, which is why the three features (instanceof patterns, records, sealed classes) tend to show up
together in modern Java codebases once a team adopts one of them.
