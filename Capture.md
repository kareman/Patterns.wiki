# Capture

Captures the current position as a range.

``` swift
public struct Capture<Wrapped:​ Pattern>:​ Pattern
```

It can be retrieved in `Parser.Match.captures` or used for decoding into Decodables.

## Inheritance

[`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Nested Type Aliases

### `Input`

``` swift
public typealias Input = Wrapped.Input
```

## Initializers

### `init(name:​_:​)`

Captures the position of `wrapped` as a range.

``` swift
@inlinable public init(name:​ String? = nil, _ wrapped:​ Wrapped)
```

#### Parameters

  - name:​ - name:​ optional name

### `init(name:​)`

Captures the current input position as an empty range.

``` swift
@inlinable public init<Input>(name:​ String? = nil) where Wrapped == NoPattern<Input>
```

#### Parameters

  - name:​ - name:​ optional name

### `init(name:​)`

Captures the current input position as an empty range.

``` swift
@inlinable public init(name:​ String? = nil) where Wrapped == NoPattern<String>
```

#### Parameters

  - name:​ - name:​ optional name

### `init(name:​_:​)`

Captures the position of `wrapped` as a range.

``` swift
@inlinable public init<Input>(name:​ String? = nil, _ wrapped:​ Literal<Input>) where Wrapped == Literal<Input>
```

#### Parameters

  - name:​ - name:​ optional name

## Properties

### `description`

``` swift
var description:​ String
```

### `name`

``` swift
let name:​ String?
```

### `wrapped`

``` swift
let wrapped:​ Wrapped
```

## Methods

### `createInstructions(_:​)`

``` swift
@inlinable public func createInstructions(_ instructions:​ inout ContiguousArray<Instruction<Input>>) throws
```
