# RepeatPattern

Repeats the `wrapped` pattern `min` times, then repeats it optionally `max-min` times.
Or an unlimited number of times if max is nil.

``` swift
public struct RepeatPattern<Wrapped: Pattern>: Pattern
```

Used by operators `*+¿`.

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Nested Type Aliases

### `Input`

``` swift
public typealias Input = Wrapped.Input
```

## Initializers

### `init(_:range:)`

``` swift
@inlinable init<R: RangeExpression>(_ wrapped: Wrapped, range: R) where R.Bound == Int
```

## Properties

### `wrapped`

``` swift
let wrapped: Wrapped
```

### `min`

``` swift
let min: Int
```

### `max`

``` swift
let max: Int?
```

### `description`

``` swift
var description: String
```

## Methods

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout ContiguousArray<Instruction<Input>>) throws
```
