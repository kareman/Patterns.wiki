# Line

Matches one line, not including newline characters.

``` swift
public struct Line<Input:​ BidirectionalCollection>:​ Pattern where Input.Element:​ CharacterLike, Input.Index == String.Index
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
@inlinable public func createInstructions(_ instructions:​ inout ContiguousArray<Instruction<Input>>) throws
```
