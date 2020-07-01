# Skip

Skips 0 or more elements until a match for the next patterns are found.

``` swift
public struct Skip: Pattern
```

If this is at the end of a pattern, it skips to the end of input.

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init()`

``` swift
public init()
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

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout Instructions) throws
```
