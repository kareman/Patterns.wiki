# Grammar

Allows for recursive patterns, also indirectly.

``` swift
@dynamicMemberLookup public class Grammar<Input: BidirectionalCollection>: Pattern where Input.Element: Hashable
```

Define subpatterns using `<-`, like this arithmetic pattern:

``` 
let g = Grammar { g in
  g.all <- g.expr • !any
  g.expr <- g.sum
  g.sum <- g.product • (("+" / "-") • g.product)*
  g.product <- g.power • (("*" / "/") • g.power)*
  g.power <- g.value • ("^" • g.power)¿
  g.value <- digit+ / "(" • g.expr • ")"
}
```

This recognises e.g. "1+2-3\*(4+3)"

> Warning: \`\`\` 
> g.a \<- g.a • g.b
> \`\`\`
>   
> will lead to infinite recursion.
>   

## Inheritance

[`Pattern`](./Pattern)

## Initializers

### `init()`

``` swift
@inlinable public init()
```

### `init()`

``` swift
@inlinable public init() where Input == String
```

### `init(_:)`

``` swift
@inlinable public convenience init(_ closure: (Grammar<Input>) -> Void)
```

### `init(_:)`

``` swift
@inlinable public convenience init(_ closure: (Grammar<String>) -> Void) where Input == String
```

## Properties

### `description`

``` swift
var description: String
```

### `patterns`

All the subpatterns and their names.

``` swift
var patterns: [(name: String, pattern: AnyPattern<Input>)]
```

### `firstPattern`

The main subpattern, which will be called when this Grammar is being used.

``` swift
var firstPattern: String?
```

## Methods

### `createInstructions(_:)`

``` swift
@inlinable public func createInstructions(_ instructions: inout ContiguousArray<Instruction<Input>>) throws
```

### `==(lhs:rhs:)`

``` swift
public static func ==<Input>(lhs: Grammar<Input>, rhs: Grammar<Input>) -> Bool
```
