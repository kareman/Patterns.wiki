# Literal

Matches a sequence of elements.

``` swift
public struct Literal<Input: BidirectionalCollection>: Pattern where Input.Element: Hashable
```

If empty, it will always succeed without consuming any input.

## Inheritance

`ExpressibleByExtendedGraphemeClusterLiteral`, `ExpressibleByStringLiteral`, `ExpressibleByUnicodeScalarLiteral`, [`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init(_:)`

``` swift
@inlinable public init(_ input: Input)
```

### `init(_:)`

Matches `sequence`.

``` swift
@inlinable public init<S: Sequence>(_ sequence: S) where S.Element == Input.Element, Input == String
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

## Methods

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout ContiguousArray<Instruction<Input>>)
```

### `&&(me:)`

Matches the following pattern without consuming any input.

``` swift
@inlinable public static prefix func &&(me: Literal) -> AndPattern<Literal>
```

> Note: in standard PEG this operator is \`&\`, but that is not allowed in Swift.
