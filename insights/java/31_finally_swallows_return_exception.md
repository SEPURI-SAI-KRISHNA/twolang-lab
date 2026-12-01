## Interview angle

The same "find the bug" exercise as the Python version, testing whether a candidate's mental model of
`finally` is "runs after, doesn't change the outcome" (wrong) versus "can completely override the outcome,
including silently discarding an active exception" (correct) — a surprisingly common misconception even
among experienced developers who've never specifically been shown this.

## Industry practice

`javac` itself warns about this (`[finally] finally clause cannot complete normally`), and any serious
static analysis setup (SpotBugs, Error Prone) flags a `return`/`break`/`continue`/`throw` inside `finally` as
a near-certain bug. Unlike some warnings that are routinely ignored, this one is treated as close to a hard
error in most style guides, precisely because the failure mode (a silently swallowed exception) is so hard to
debug after the fact — there's no trace left to follow.
