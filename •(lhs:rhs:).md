# •(lhs:rhs:)

First tries the pattern to the left, if that succeeds it tries the pattern to the right.

``` swift
@inlinable public func •<Left, Right>(lhs: Left, rhs: Right) -> Concat<Left, Right>
```

# •(lhs:rhs:)

First tries the pattern to the left, if that succeeds it tries the pattern to the right.

``` swift
@inlinable public func •<Right>(lhs: Literal, rhs: Right) -> Concat<Literal, Right>
```

# •(lhs:rhs:)

First tries the pattern to the left, if that succeeds it tries the pattern to the right.

``` swift
@inlinable public func •<Left>(lhs: Left, rhs: Literal) -> Concat<Left, Literal>
```

# •(lhs:rhs:)

First tries the pattern to the left, if that succeeds it tries the pattern to the right.

``` swift
@inlinable public func •(lhs: Literal, rhs: Literal) -> Concat<Literal, Literal>
```

# •(lhs:rhs:)

``` swift
@inlinable public func •(lhs: AndPattern<OneOf>, rhs: OneOf) -> OneOf
```

# •(lhs:rhs:)

``` swift
@inlinable public func •<P: Pattern>(lhs: Concat<P, AndPattern<OneOf>>, rhs: OneOf) -> Concat<P, OneOf>
```

# •(lhs:rhs:)

``` swift
@inlinable public func •(lhs: NotPattern<OneOf>, rhs: OneOf) -> OneOf
```

# •(lhs:rhs:)

``` swift
@inlinable public func •<P: Pattern>(lhs: Concat<P, NotPattern<OneOf>>, rhs: OneOf) -> Concat<P, OneOf>
```
