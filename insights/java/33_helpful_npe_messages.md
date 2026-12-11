## Interview angle

Not usually asked directly, but worth knowing for anyone who's debugged a production `NullPointerException`
recently — pointing out that modern Java names the exact null reference in a chain, and that this depends on
compiling with debug info, shows real hands-on incident-response experience versus textbook knowledge.

## Industry practice

This feature (JEP 358, on by default since Java 15) has measurably shortened real incident debugging time —
a chained call like `order.getCustomer().getAddress().getCity()` throwing used to require staring at line
numbers and guessing; now the message names the exact null link. It's a strong argument for always shipping
with full debug info (`-g`, which most build tools already default to) specifically because stripping it
trades a small binary size reduction for meaningfully worse production stack traces.
