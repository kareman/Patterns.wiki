# Concat

A pattern which first tries the `first` pattern,
if that succeeds it continues with the `second` pattern.

``` swift
public struct Concat<First: Pattern, Second: Pattern>: Pattern
```

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init(_:_:)`

``` swift
@inlinable init(_ first: First, _ second: Second)
```

## Properties

### `first`

``` swift
let first: First
```

### `second`

``` swift
let second: Second
```

### `description`

``` swift
var description: String
```

## Methods

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout Instructions) throws
```
