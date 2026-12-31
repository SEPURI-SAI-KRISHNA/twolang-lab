## Interview angle

"Walk me through the exact order of execution when I construct a subclass instance for the first time" is a
thorough, layered question — static blocks, instance blocks, and constructors, across both superclass and
subclass, in the right order. Few candidates get every step right from memory, which makes it a good way to
gauge precision under a detailed technical question rather than a pass/fail knowledge check.

## Industry practice

Instance initializer blocks are rare in everyday application code — most initialization logic just lives in
the constructor. Static initializer blocks are more common, used for one-time setup of static state that's
more complex than a single expression (populating a static lookup table, loading configuration once per
class). Understanding the full ordering matters most when debugging surprising behavior in class hierarchies
with non-trivial static state, where the order of static initialization across related classes can matter.
