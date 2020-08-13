# NotPattern

A pattern which only succeeds if the `wrapped` pattern fails.
The next pattern will continue from where `wrapped` started.

``` swift
public struct NotPattern<Wrapped: Pattern>: Pattern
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
@inlinable init(_ wrapped: Wrapped)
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
