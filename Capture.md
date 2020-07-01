# Capture

Captures the current position as a range.

``` swift
public struct Capture<Wrapped: Pattern>: Pattern
```

It can be retrieved in `Parser.Match.captures` or used for decoding into Decodables.

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init(name:_:)`

Captures the position of `wrapped` as a range.

``` swift
@inlinable public init(name: String? = nil, _ wrapped: Wrapped)
```

#### Parameters

  - name: - name: optional name

## Properties

### `description`

``` swift
var description: String
```

### `name`

``` swift
let name: String?
```

### `wrapped`

``` swift
let wrapped: Wrapped
```

## Methods

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout Instructions) throws
```
