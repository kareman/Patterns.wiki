# Line.Start

Matches the start of a line, including the start of input.

``` swift
public struct Start: Pattern
```

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init()`

``` swift
@inlinable public init()
```

### `init()`

``` swift
@inlinable public init() where Input == String
```

## Properties

### `description`

``` swift
var description: String
```

### `regex`

``` swift
var regex: String
```

## Methods

### `parse(_:at:)`

``` swift
@inlinable func parse(_ input: Input, at index: Input.Index) -> Bool
```

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout ContiguousArray<Instruction<Input>>)
```
