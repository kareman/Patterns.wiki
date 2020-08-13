# Grammar.CallPattern

Calls another subpattern in a grammar.

``` swift
public struct CallPattern: Pattern
```

## Inheritance

[`Pattern`](./Pattern)

## Initializers

### `init(grammar:name:)`

``` swift
@inlinable init(grammar: Grammar, name: String)
```

## Properties

### `grammar`

The grammar that contains the subpattern being called.

``` swift
let grammar: Grammar<Input>
```

### `name`

The name of the subpattern being called.

``` swift
let name: String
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
