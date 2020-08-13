# Skip

Skips 0 or more elements until a match for the next patterns are found.

``` swift
public struct Skip<Input:​ BidirectionalCollection>:​ Pattern where Input.Element:​ Hashable
```

If this is at the end of a pattern, it skips to the end of input.

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init()`

``` swift
public init()
```

### `init()`

``` swift
public init() where Input == String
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
@inlinable public func createInstructions(_ instructions:​ inout ContiguousArray<Instruction<Input>>) throws
```
