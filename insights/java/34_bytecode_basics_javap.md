## Interview angle

Rarely tested directly, but a great "how deep does your curiosity go" conversation starter — asking a
candidate to predict what a piece of code compiles to (does a `for` loop get special bytecode? does
autoboxing really call a method?) and then showing them `javap -c` output is a memorable way to gauge
genuine interest in how the JVM works versus surface-level API familiarity.

## Industry practice

`javap` is a real, if occasional, debugging tool — used to verify what a tricky piece of code actually
compiles to (does this really autobox here? did this generic method actually get erased the way I expect?),
or to inspect a `.class` file when source isn't available. It's also foundational for understanding
performance discussions around autoboxing, escape analysis, and JIT behavior — you can't reason precisely
about "does this allocate" without being able to check the actual bytecode.
