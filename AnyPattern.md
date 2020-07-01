# AnyPattern

A type erased wrapper around a pattern.
Can be used to store patterns in arrays and non-generic variables.

``` swift
public struct AnyPattern: Pattern
```

## Inheritance

`ExpressibleByStringInterpolation`, [`Pattern`](./Pattern)

## Initializers

### `init(_:)`

``` swift
public init(_ p: Pattern)
```

### `init(_:)`

``` swift
@inlinable public init(_ p: AnyPattern)
```

### `init(_:)`

``` swift
public init(_ p: Literal)
```

### `init(stringLiteral:)`

``` swift
@inlinable public init(stringLiteral value: String)
```

### `init(stringInterpolation:)`

``` swift
@inlinable public init(stringInterpolation: StringInterpolation)
```

## Properties

### `_instructions`

``` swift
let _instructions: (inout Instructions) throws -> Void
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
@inlinable public func createInstructions(_ instructions: inout Instructions) throws
```
