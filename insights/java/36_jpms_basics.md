## Interview angle

A good "have you worked on a modular Java project" question — knowing that `exports` controls visibility
even for `public` classes (something package-private access never did across a whole codebase) shows real
hands-on JPMS exposure rather than just having read that "Java 9 added modules."

## Industry practice

JPMS adoption in application code has been slower and more contentious than most Java 9+ features —
plenty of large codebases still use the classic classpath rather than the module path, partly due to
migration friction with libraries that weren't module-aware early on. Where it *is* embraced, it's valued
specifically for the encapsulation guarantee: a library author can genuinely hide internal packages from
consumers, something package-private visibility alone could never enforce across JAR boundaries on a
classpath.
