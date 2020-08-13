# OrPattern

A pattern which first tries the `first` pattern,
if that fails it tries the `second` pattern from the same position.

``` swift
public struct OrPattern<First: Pattern, Second: Pattern>: Pattern where First.Input == Second.Input
```

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Nested Type Aliases

### `Input`

``` swift
public typealias Input = First.Input
```

## Initializers

### `init(_:or:)`

``` swift
@inlinable init(_ first: First, or second: Second)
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
@inlinable public func createInstructions(_ instructions: inout ContiguousArray<Instruction<Input>>) throws
```
