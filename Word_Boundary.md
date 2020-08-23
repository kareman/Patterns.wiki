# Word.Boundary

Detects boundaries between words.

``` swift
public struct Boundary: Pattern
```

Uses rules from https://www.unicode.org/reports/tr29/\#Word\_Boundary\_Rules .

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Nested Type Aliases

### `Input`

``` swift
public typealias Input = String
```

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `description`

``` swift
let description: String
```

### `regex`

``` swift
var regex: String
```

## Methods

### `parse(_:at:)`

``` swift
@usableFromInline func parse(_ input: Input, at index: Input.Index) -> ParsedRange?
```

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout ContiguousArray<Instruction<Input>>)
```
