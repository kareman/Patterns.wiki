# OneOf

Matches and consumes a single element.

``` swift
public struct OneOf: Pattern, RegexConvertible
```

## Inheritance

[`OneOfConvertible`](./OneOfConvertible), [`Pattern`](./Pattern), [`RegexConvertible`](./RegexConvertible)

## Initializers

### `init(description:regex:group:)`

``` swift
@usableFromInline init(description: String, regex: String? = nil, group: Group<Input.Element>)
```

### `init(description:regex:contains:)`

Matches any element for which `contains` returns `true`.

``` swift
@inlinable public init(description: String, regex: String? = nil, contains: @escaping (Input.Element) -> Bool)
```

#### Parameters

  - description: - description: A descriptive identifier for textual representation of the pattern.
  - regex: - regex: An optional regex matching the same elements.
  - contains: - contains: A closure returning true for any element that matches.

### `init(_:)`

Matches any elements in `elements`.

``` swift
@inlinable public init<S: Sequence>(_ elements: S) where S.Element == Input.Element
```

#### Parameters

  - elements: - elements: A sequence of elements to match.

### `init(not:)`

Matches any elements *not* in `elements`.

``` swift
@inlinable public init<S: Sequence>(not elements: S) where S.Element == Input.Element
```

#### Parameters

  - elements: - elements: A sequence of elements *not* to match.

### `init(_:)`

Matches any of the provided elements.

``` swift
@inlinable public init(_ oneofs: OneOfConvertible)
```

### `init(not:)`

Matches anything that is *not* among the provided elements.

``` swift
@inlinable public init(not oneofs: OneOfConvertible)
```

## Properties

### `group`

``` swift
let group: Group<Input.Element>
```

### `description`

``` swift
let description: String
```

### `_regex`

``` swift
let _regex: String?
```

### `regex`

``` swift
var regex: String
```

### `patterns`

Predefined OneOf patterns.

``` swift
let patterns: [OneOf]
```

## Methods

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout Instructions)
```

### `contains(_:)`

``` swift
@inlinable public func contains(_ char: Pattern.Input.Element) -> Bool
```

### `patterns(for:)`

All the predefined OneOf patterns that match `element`.

``` swift
public static func patterns(for element: Input.Element) -> [OneOf]
```

### `patterns(for:)`

The predefined OneOf patterns that match *all* the elements in `sequence`.

``` swift
public static func patterns<S: Sequence>(for sequence: S) -> [OneOf] where S.Element == Input.Element
```
