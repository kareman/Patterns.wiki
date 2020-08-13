# Line.End

Matches the end of a line, including the end of input.

``` swift
public struct End:​ Pattern
```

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
var description:​ String
```

### `regex`

``` swift
var regex:​ String
```

## Methods

### `createInstructions(_:​)`

``` swift
@inlinable public func createInstructions(_ instructions:​ inout ContiguousArray<Instruction<Input>>)
```
