# Word.Boundary

Detects boundaries between words.

``` swift
public struct Boundary:​ Pattern
```

Uses rules from https:​//www.unicode.org/reports/tr29/\#Word\_Boundary\_Rules .

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Properties

### `description`

``` swift
let description:​ String = "Word.boundary"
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
