# NotPattern

A pattern which only succeeds if the `wrapped` pattern fails.
The next pattern will continue from where `wrapped` started.

``` swift
public struct NotPattern<Wrapped: Pattern>: Pattern
```

## Inheritance

[`Pattern`](./Pattern)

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
@inlinable public func createInstructions(_ instructions: inout Instructions) throws
```
