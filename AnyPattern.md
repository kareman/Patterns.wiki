# AnyPattern

A type erased wrapper around a pattern.
Can be used to store patterns in arrays and non-generic variables.

``` swift
public struct AnyPattern<Input: BidirectionalCollection>: Pattern where Input.Element: Hashable
```

## Inheritance

`ExpressibleByExtendedGraphemeClusterLiteral`, `ExpressibleByStringInterpolation`, `ExpressibleByStringLiteral`, `ExpressibleByUnicodeScalarLiteral`, [`Pattern`](./Pattern)

## Initializers

### `init(_:)`

``` swift
public init<P: Pattern>(_ p: P) where Input == P.Input
```

### `init(_:)`

``` swift
@inlinable public init(_ p: AnyPattern)
```

### `init(_:)`

``` swift
public init(_ p: Literal<Input>)
```

## Properties

### `_instructions`

``` swift
let _instructions: (inout ContiguousArray<Instruction<Input>>) throws -> Void
```

### `_description`

``` swift
let _description: () -> String
```

### `description`

``` swift
var description: String
```

### `wrapped`

The wrapped pattern. If you know the exact type you can unwrap it again.

``` swift
let wrapped: Any
```

## Methods

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout ContiguousArray<Instruction<Input>>) throws
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: AnyPattern, rhs: AnyPattern) -> Bool
```
