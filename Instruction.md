# Instruction

The instructions used by patterns in `createInstructions`.

``` swift
public enum Instruction<Input: BidirectionalCollection> where Input.Element: Hashable
```

Unless otherwise noted, each instruction moves on to the next instruction after it has finished.

## Nested Type Aliases

### `Distance`

``` swift
public typealias Distance = Int
```

## Enumeration Cases

### `elementEquals`

Succeeds if the current element equals this element. Advances index to the next element.

``` swift
case elementEquals(: Input.Element)
```

### `checkElement`

Succeeds if the closure returns true when passed the current element. Advances index to the next element.

``` swift
case checkElement(: (Input.Element) -> Bool)
```

### `checkIndex`

Succeeds if the closure returns true when passed the input and the input index + `atIndexOffset`.

``` swift
case checkIndex(: (Input, Input.Index) -> Bool, atIndexOffset: Int)
```

### `moveIndex`

Moves the input index by `offset`.

``` swift
case moveIndex(offset: Distance)
```

### `jump`

Continues with the instruction at `offset` relative to this instruction.

``` swift
case jump(offset: Distance)
```

### `search`

Sets the input index to the output from the closure.
If the output is nil, the instruction fails.

``` swift
case search(: (Input, Input.Index) -> Input.Index?)
```

### `captureStart`

Stores (current input index - `atIndexOffset`) as the beginning of capture `name`

``` swift
case captureStart(name: String?, atIndexOffset: Int)
```

### `captureEnd`

Stores (current input index - `atIndexOffset`) as the end of the most recently started capture.

``` swift
case captureEnd(atIndexOffset: Int)
```

### `choice`

Stores a snapshot of the current state, with input index set to (current + `atIndexOffset`).

``` swift
case choice(offset: Distance, atIndexOffset: Int)
```

If there is a future failure the snapshot will be restored
and the instruction at `offset` (relative to this instruction) will be called.

### `choiceEnd`

Signals the end of a choice. Doesn't do anything else.
Used as a barrier across which instructions cannot be moved.

``` swift
case choiceEnd
```

### `commit`

Discards the state saved by previous `.choice`, because the instructions since then have completed
successfully and the alternative instructions at the previous `.choice` are no longer needed.

``` swift
case commit
```

### `openCall`

Will be replaced by .call in preprocessing. Is never executed.

``` swift
case openCall(name: String)
```

### `call`

Goes to the subpattern at `offset` relative to this instruction.
When the subpattern finishes we move on to the instruction after this.

``` swift
case call(offset: Distance)
```

### `` `return` ``

Returns from this subpattern to the instruction after where this was called from.

``` swift
case `return`
```

### `fail`

Signals a failure.

``` swift
case fail
```

The snapshot from the previous `.choice` is restored, if there aren't any left we stop matching altogether.

### `match`

A match has been successfully completed\!

``` swift
case match
```

Will not continue with further instructions.

### `skip`

Will be replaced in preprocessing. Is never executed.

``` swift
case skip
```

## Properties

### `isMovable`

Can this instruction be moved by `moveMovablesForward`?

``` swift
var isMovable: Bool
```

### `stopsMovables`

Does this instruction prohibit `moveMovablesForward` from moving anything past it?

``` swift
var stopsMovables: Bool
```

### `any`

Succeeds anywhere except at the end of the input.

``` swift
var any: Self
```

### `captureEnd`

Stores the current input index as the end of the most recently started capture.

``` swift
var captureEnd: Self
```

### `movesIndexBy`

The offset by which this instruction will move the input index.

``` swift
var movesIndexBy: Int?
```

### `doesNotDoAnything`

Returns false only if instruction has no effect.

``` swift
var doesNotDoAnything: Bool
```

## Methods

### `captureStart(name:)`

Stores the current input index as the beginning of capture `name`

``` swift
@inlinable public static func captureStart(name: String?) -> Self
```

### `checkIndex(_:)`

Succeeds if the closure returns true when passed the input and the input index.

``` swift
@inlinable public static func checkIndex(_ test: @escaping (Input, Input.Index) -> Bool) -> Self
```

### `choice(offset:)`

Stores a snapshot of the current state.

``` swift
@inlinable public static func choice(offset: Int) -> Instruction
```

If there is a future failure the snapshot will be restored
and the instruction at `offset` (relative to this instruction) will be called.
