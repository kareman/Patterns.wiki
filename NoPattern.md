# NoPattern

A pattern that does absolutely nothing.

``` swift
public struct NoPattern<Input:​ BidirectionalCollection>:​ Pattern where Input.Element:​ Hashable
```

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init()`

``` swift
@inlinable public init()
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
