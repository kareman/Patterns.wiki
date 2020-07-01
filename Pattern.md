# Pattern

Something that can create Instructions for the Parser.

``` swift
public protocol Pattern: CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`

## Requirements

## Input

``` swift
typealias Input = String
```

## ParsedRange

``` swift
typealias ParsedRange = Range<Input.Index>
```

## Instructions

``` swift
typealias Instructions = ContiguousArray<Instruction<Input>>
```

## createInstructions(\_:)

Appends Instructions for the Parser to `instructions`.

``` swift
@inlinable func createInstructions(_ instructions: inout Instructions) throws
```

## createInstructions()

Returns Instructions for the Parser.

``` swift
@inlinable func createInstructions() throws -> Instructions
```
