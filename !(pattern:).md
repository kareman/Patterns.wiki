# \!(pattern:​)

Will only succeed if the following pattern fails. Does not consume any input.

``` swift
@inlinable public prefix func !<P:​ Pattern>(pattern:​ P) -> NotPattern<P>
```

# \!(pattern:​)

Will only succeed if the following pattern fails. Does not consume any input.

``` swift
@inlinable public prefix func !<Input>(pattern:​ Literal<Input>) -> NotPattern<Literal<Input>>
```
