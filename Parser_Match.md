# Parser.Match

Contains information about a patterns successfully completed match.

``` swift
public struct Match: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init(endIndex:captures:)`

``` swift
@inlinable init(endIndex: Input.Index, captures: [(name: String?, range: Range<Input.Index>)])
```

### `init(_:instructions:)`

``` swift
@usableFromInline init(_ thread: VMEngine<Input>.Thread, instructions: VMEngine<Input>.Instructions)
```

## Properties

### `endIndex`

The position in the input when the pattern completed.

``` swift
let endIndex: Input.Index
```

> Note: If the last part of the pattern is a \`\!\` or \`&&\`, \`endIndex\` is the position when that last part \*started\*.

### `captures`

The names and ranges of all captures.

``` swift
let captures: [(name: String?, range: Range<Input.Index>)]
```

### `range`

The range from the beginning of the first capture to the end of the last one.
If there are no captures, the empty range at the `endIndex` of this Match.

``` swift
var range: Range<Input.Index>
```

### `captureNames`

The names of all the captures.

``` swift
var captureNames: Set<String>
```

## Methods

### `==(lhs:rhs:)`

``` swift
@inlinable public static func ==(lhs: Parser<Input>.Match, rhs: Parser<Input>.Match) -> Bool
```

### `description(using:)`

``` swift
public func description(using input: Input) -> String
```
