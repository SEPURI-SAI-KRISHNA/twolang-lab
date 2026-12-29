## Interview angle

A common "have you dealt with classpath hell" question: "why would you get a `ClassCastException` between
two objects that both claim to be the same class?" The answer — they were loaded by two *different*
classloaders, so the JVM considers them genuinely different types despite an identical name — is a real,
if infrequent, production issue that only makes sense once you understand the classloader hierarchy.

## Industry practice

Most application developers never think about classloaders directly, but anyone working with plugin
systems, application servers, or OSGi-style modular deployments hits classloader isolation issues eventually
— the same class loaded by two different classloaders is treated as two unrelated types, which explains
otherwise baffling `ClassCastException`s between objects that look identical. Delegation (checking the
parent before trying to load yourself) is exactly what prevents a malicious or accidental same-named class on
the classpath from shadowing core JDK classes.
