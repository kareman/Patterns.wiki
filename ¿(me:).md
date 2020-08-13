# ¿(me:​)

Tries the preceding pattern, and continues even if it fails.

``` swift
@inlinable public postfix func ¿<P:​ Pattern>(me:​ P) -> RepeatPattern<P>
```

# ¿(me:​)

Tries the preceding pattern, and continues even if it fails.

``` swift
@inlinable public postfix func ¿<Input>(me:​ Literal<Input>) -> RepeatPattern<Literal<Input>>
```
