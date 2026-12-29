## Interview angle

"Implement a class that logs every attribute access" is a good practical exercise that naturally leads to
this distinction — candidates who reach for `__getattribute__` when `__getattr__` would suffice (or vice
versa) reveal whether they understand the "always runs" vs "only on failure" split, not just that both
hooks exist.

## Industry practice

`__getattr__` is the common, safer tool — used for computed properties, proxy objects, and lazy attribute
loading (an ORM lazily fetching a related object on first access is a classic real example). Overriding
`__getattribute__` is rarer and riskier: get it wrong and you can break attribute access for the *entire*
class, including its own internals, in ways that are easy to miss until something subtly fails. Most
production code that needs attribute interception reaches for `__getattr__` or `@property` well before
`__getattribute__`.
