# Types

  - [Line](./Line):​
    Matches one line, not including newline characters.
  - [Line.Start](./Line_Start):​
    Matches the start of a line, including the start of input.
  - [Line.End](./Line_End):​
    Matches the end of a line, including the end of input.
  - [Literal](./Literal):​
    Matches a sequence of elements.
  - [OneOf](./OneOf):​
    Matches and consumes a single element.
  - [Word](./Word)
  - [Word.Boundary](./Word_Boundary):​
    Detects boundaries between words.
  - [Parser.Match.MatchDecoder](./Parser_Match_MatchDecoder)
  - [Grammar](./Grammar):​
    Allows for recursive patterns, also indirectly.
  - [Grammar.CallPattern](./Grammar_CallPattern):​
    Calls another subpattern in a grammar.
  - [AndPattern](./AndPattern):​
    A pattern which matches the `wrapped` pattern, without consuming any input.
  - [AnyPattern](./AnyPattern):​
    A type erased wrapper around a pattern.
    Can be used to store patterns in arrays and non-generic variables.
  - [AnyPattern.StringInterpolation](./AnyPattern_StringInterpolation)
  - [Capture](./Capture):​
    Captures the current position as a range.
  - [NoPattern](./NoPattern):​
    A pattern that does absolutely nothing.
  - [OrPattern](./OrPattern):​
    A pattern which first tries the `first` pattern,
    if that fails it tries the `second` pattern from the same position.
  - [Concat](./Concat):​
    A pattern which first tries the `first` pattern,
    if that succeeds it continues with the `second` pattern.
  - [NotPattern](./NotPattern):​
    A pattern which only succeeds if the `wrapped` pattern fails.
    The next pattern will continue from where `wrapped` started.
  - [RepeatPattern](./RepeatPattern):​
    Repeats the `wrapped` pattern `min` times, then repeats it optionally `max-min` times.
    Or an unlimited number of times if max is nil.
  - [Skip](./Skip):​
    Skips 0 or more elements until a match for the next patterns are found.
  - [Parser](./Parser):​
    Takes a pattern, optimises it and tries to match it over an input.
  - [Parser.PatternError](./Parser_PatternError):​
    Indicates a problem with a malformed pattern.
  - [Parser.Match](./Parser_Match):​
    Contains information about a patterns successfully completed match.
  - [Instruction](./Instruction):​
    The instructions used by patterns in `createInstructions`.

# Protocols

  - [CharacterLike](./CharacterLike)
  - [OneOfConvertible](./OneOfConvertible):​
    A type that `OneOf` can use.
  - [Pattern](./Pattern):​
    Something that can create Instructions for the Parser.
  - [RegexConvertible](./RegexConvertible):​
    A pattern that can be converted to regex.

# Operators

  - [•(lhs:​rhs:​)](./%E2%80%A2\(lhs:​rhs:​\))
  - [•(lhs:​rhs:​)](./%E2%80%A2\(lhs:​rhs:​\))
  - [•(lhs:​rhs:​)](./%E2%80%A2\(lhs:​rhs:​\))
  - [•(lhs:​rhs:​)](./%E2%80%A2\(lhs:​rhs:​\))
  - [/(lhs:​rhs:​)](.//\(lhs:​rhs:​\))
  - [/(lhs:​rhs:​)](.//\(lhs:​rhs:​\))
  - [\<-(call:​pattern:​)](./%3C-\(call:​pattern:​\)):​
    Used by grammars to define subpatterns with `g.a <- ...`.
  - [\<-(call:​capture:​)](./%3C-\(call:​capture:​\)):​
    In case of `g.name <- Capture(...)`, names the nameless Capture "name".
  - [/(p1:​p2:​)](.//\(p1:​p2:​\)):​
    First tries the pattern to the left,
    if that fails it tries the pattern to the right from the same position.
  - [/(p1:​p2:​)](.//\(p1:​p2:​\)):​
    First tries the pattern to the left,
    if that fails it tries the pattern to the right from the same position.
  - [/(p1:​p2:​)](.//\(p1:​p2:​\)):​
    First tries the pattern to the left,
    if that fails it tries the pattern to the right from the same position.
  - [/(p1:​p2:​)](.//\(p1:​p2:​\)):​
    First tries the pattern to the left,
    if that fails it tries the pattern to the right from the same position.
  - [/(p1:​p2:​)](.//\(p1:​p2:​\)):​
    First tries the pattern to the left,
    if that fails it tries the pattern to the right from the same position.
  - [•(lhs:​rhs:​)](./%E2%80%A2\(lhs:​rhs:​\)):​
    First tries the pattern to the left, if that succeeds it tries the pattern to the right.
  - [•(lhs:​rhs:​)](./%E2%80%A2\(lhs:​rhs:​\)):​
    First tries the pattern to the left, if that succeeds it tries the pattern to the right.
  - [•(lhs:​rhs:​)](./%E2%80%A2\(lhs:​rhs:​\)):​
    First tries the pattern to the left, if that succeeds it tries the pattern to the right.
  - [•(lhs:​rhs:​)](./%E2%80%A2\(lhs:​rhs:​\)):​
    First tries the pattern to the left, if that succeeds it tries the pattern to the right.
  - [\!(pattern:​)](./!\(pattern:​\)):​
    Will only succeed if the following pattern fails. Does not consume any input.
  - [\!(pattern:​)](./!\(pattern:​\)):​
    Will only succeed if the following pattern fails. Does not consume any input.
  - [\*(me:​)](./*\(me:​\)):​
    Repeats the preceding pattern 0 or more times.
  - [\*(me:​)](./*\(me:​\)):​
    Repeats the preceding pattern 0 or more times.
  - [+(me:​)](./+\(me:​\)):​
    Repeats the preceding pattern 1 or more times.
  - [+(me:​)](./+\(me:​\)):​
    Repeats the preceding pattern 1 or more times.
  - [¿(me:​)](./%C2%BF\(me:​\)):​
    Tries the preceding pattern, and continues even if it fails.
  - [¿(me:​)](./%C2%BF\(me:​\)):​
    Tries the preceding pattern, and continues even if it fails.

# Global Functions

  - [...(lhs:​rhs:​)](./___\(lhs:​rhs:​\))
  - [..\<(lhs:​rhs:​)](./__%3C\(lhs:​rhs:​\))

# Global Variables

  - [any](./any):​
    Succeeds anywhere except for at the end of input, and consumes 1 element.
  - [letter](./letter):​
    Matches one character representing a letter, i.e. where `Character.isLetter` is `true`.
  - [lowercase](./lowercase):​
    Matches one character representing a lowercase character, i.e. where `Character.isLowercase` is `true`.
  - [uppercase](./uppercase):​
    Matches one character representing an uppercase character, i.e. where `Character.isUppercase` is `true`.
  - [digit](./digit):​
    Matches one character representing a whole number, i.e. where `Character.isWholeNumber` is `true`.
  - [alphanumeric](./alphanumeric):​
    Matches one letter or one digit.
  - [newline](./newline):​
    Matches one character representing a newline, i.e. where `Character.isNewline` is `true`.
  - [whitespace](./whitespace):​
    Matches one character representing whitespace (including newlines), i.e. where `Character.isWhitespace` is `true`.
  - [punctuation](./punctuation):​
    Matches one character representing punctuation, i.e. where `Character.isPunctuation` is `true`.
  - [symbol](./symbol):​
    Matches one character representing a symbol, i.e. where `Character.isSymbol` is `true`.
  - [hexDigit](./hexDigit):​
    Matches one character representing a hexadecimal digit, i.e. where `Character.isHexDigit` is `true`.
  - [ascii](./ascii):​
    Matches one ASCII character, i.e. where `Character.isASCII` is `true`.
  - [mathSymbol](./mathSymbol):​
    Matches one character representing a mathematical symbol, i.e. where `Character.isMathSymbol` is `true`.
  - [currencySymbol](./currencySymbol):​
    Matches one character representing a currency symbol, i.e. where `Character.isCurrencySymbol` is `true`.
