# AnyPattern.StringInterpolation

``` swift
public struct StringInterpolation: StringInterpolationProtocol
```

## Inheritance

`StringInterpolationProtocol`

## Initializers

### `init(literalCapacity:interpolationCount:)`

``` swift
@inlinable public init(literalCapacity: Int, interpolationCount: Int)
```

## Properties

### `patterns`

``` swift
var patterns
```

## Methods

### `appendLiteral(_:)`

``` swift
@inlinable public mutating func appendLiteral(_ literal: String)
```

### `appendInterpolation(_:)`

``` swift
@inlinable public mutating func appendInterpolation(_ newpatterns: Pattern)
```
