# AndPattern

A pattern which matches the `wrapped` pattern, without consuming any input.

``` swift
public struct AndPattern<Wrapped: Pattern>: Pattern
```

## Inheritance

[`Pattern`](./Pattern)

## Nested Type Aliases

### `Input`

``` swift
public typealias Input = Wrapped.Input
```

## Initializers

### `init(_:)`

``` swift
@usableFromInline init(_ wrapped: Wrapped)
```

## Properties

### `wrapped`

``` swift
let wrapped: Wrapped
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
