# Literal

Matches a sequence of elements.

``` swift
public struct Literal: Pattern
```

If empty, it will always succeed without consuming any input.

## Inheritance

`ExpressibleByStringLiteral`, [`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init(_:)`

Matches `sequence`.

``` swift
@inlinable public init<S: Sequence>(_ sequence: S) where S.Element == Pattern.Input.Element
```

### `init(_:)`

Matches this character.

``` swift
@inlinable public init(_ character: Character)
```

### `init(stringLiteral:)`

``` swift
@inlinable public init(stringLiteral value: StaticString)
```

## Properties

### `elements`

``` swift
let elements: Input
```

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
@inlinable public func createInstructions(_ instructions: inout Instructions)
```

### `&&(me:)`

Matches the following pattern without consuming any input.

``` swift
@inlinable public static prefix func &&(me: Literal) -> AndPattern<Literal>
```
