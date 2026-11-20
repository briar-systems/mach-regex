[regex](README.md) / **syntax**

# regex.syntax

the syntax of RE2 regular expressions: parsing a pattern into an Ast

the Ast is the contract between the parser and the compiler. it keeps unicode
class names symbolic, so resolving them against the unicode tables is the
compiler's work.

Source: [`src/syntax.mach`](../../src/syntax.mach)

| Forwards | |
| :--- | :--- |
| [`Ast`](#ast), [`Capture`](#capture), [`Class`](#class), [`Flags`](#flags), [`Item`](#item), [`Literal`](#literal), [`Node`](#node), [`Range`](#range), [`Repeat`](#repeat), [`Set`](#set), [`Span`](#span), [`Unicode`](#unicode), [`UNBOUNDED`](#unbounded), [`dnit`](#dnit), [`groups`](#groups), [`Error`](#error), [`Kind`](#kind), [`text`](#text), [`parse`](#parse) | |

---

## Forwards

### Ast

Forwards [`regex.syntax.tree.Ast`](syntax/tree.md#ast).

```mach
pub rec Ast {
    nodes:   Vector[Node];
    kids:    Vector[usize];
    classes: Vector[Class];
    items:   Vector[Item];
    ranges:  Vector[Range];
    names:   Vector[View];
    root:    usize;
}
```

a parsed pattern

### Capture

Forwards [`regex.syntax.tree.Capture`](syntax/tree.md#capture).

```mach
pub rec Capture {
    index: u32;
    name:  View;
    sub:   usize;
}
```

a capturing group

### Class

Forwards [`regex.syntax.tree.Class`](syntax/tree.md#class).

```mach
pub rec Class {
    items:   Span;
    negated: bool;
    fold:    bool;
}
```

a character class

it matches the union of its items, folded when fold is set, then
complemented when negated is set.

### Flags

Forwards [`regex.syntax.tree.Flags`](syntax/tree.md#flags).

```mach
pub rec Flags {
    fold:      bool;
    multiline: bool;
    dotnl:     bool;
    ungreedy:  bool;
}
```

the flags in force where a node was parsed

### Item

Forwards [`regex.syntax.tree.Item`](syntax/tree.md#item).

```mach
pub tag Item: u8 {
    set:     Set;
    unicode: Unicode;
}
```

one member of a character class

a negated member is folded before it is negated, as RE2 does, so (?i)\\W
excludes every case variant of a word character.

### Literal

Forwards [`regex.syntax.tree.Literal`](syntax/tree.md#literal).

```mach
pub rec Literal {
    cp:   u32;
    fold: bool;
}
```

one code point to match

### Node

Forwards [`regex.syntax.tree.Node`](syntax/tree.md#node).

```mach
pub tag Node: u8 {
    empty;
    literal: Literal;
    class:   usize;
    any;
    any_but_newline;
    begin_line;
    end_line;
    begin_text;
    end_text;
    word_boundary;
    not_word_boundary;
    capture:   Capture;
    repeat:    Repeat;
    concat:    Span;
    alternate: Span;
}
```

one node of a parsed pattern

### Range

Forwards [`regex.syntax.tree.Range`](syntax/tree.md#range).

```mach
pub rec Range {
    lo: u32;
    hi: u32;
}
```

a range of code points, both ends included

### Repeat

Forwards [`regex.syntax.tree.Repeat`](syntax/tree.md#repeat).

```mach
pub rec Repeat {
    sub:    usize;
    min:    u32;
    max:    u32;
    greedy: bool;
}
```

a repetition

### Set

Forwards [`regex.syntax.tree.Set`](syntax/tree.md#set).

```mach
pub rec Set {
    ranges:  Span;
    negated: bool;
}
```

a set of code point ranges within a class

### Span

Forwards [`regex.syntax.tree.Span`](syntax/tree.md#span).

```mach
pub rec Span {
    start: usize;
    len:   usize;
}
```

a run of entries in one of the Ast's vectors

### Unicode

Forwards [`regex.syntax.tree.Unicode`](syntax/tree.md#unicode).

```mach
pub rec Unicode {
    name:    View;
    negated: bool;
    offset:  usize;
}
```

a unicode class named by \\p or \\P, resolved when the pattern is compiled

### UNBOUNDED

Forwards [`regex.syntax.tree.UNBOUNDED`](syntax/tree.md#constants).

```mach
pub val UNBOUNDED: u32 = 0xFFFFFFFF
```

the most a repetition may take, standing for no upper bound

### dnit

Forwards [`regex.syntax.tree.dnit`](syntax/tree.md#dnit).

```mach
pub fun dnit(ast: *Ast)
```

release everything an Ast holds

### groups

Forwards [`regex.syntax.tree.groups`](syntax/tree.md#groups).

```mach
pub fun groups(ast: *Ast) usize
```

the number of capturing groups, not counting the whole match

### Error

Forwards [`regex.syntax.errors.Error`](syntax/errors.md#error).

```mach
pub rec Error {
    kind:   Kind;
    offset: usize;
}
```

a syntax error

### Kind

Forwards [`regex.syntax.errors.Kind`](syntax/errors.md#kind).

```mach
pub tag Kind: u8 {
    missing_bracket;
    missing_paren;
    unexpected_paren;
    trailing_backslash;
    invalid_escape;
    missing_repeat_argument;
    invalid_repeat_op;
    invalid_repeat_size;
    invalid_char_class;
    invalid_char_range;
    invalid_named_capture;
    duplicate_capture_name;
    invalid_perl_op;
    invalid_utf8;
    nesting_depth;
    large;
    memory;
}
```

the kind of a syntax error

### text

Forwards [`regex.syntax.errors.text`](syntax/errors.md#text).

```mach
pub fun text(k: Kind) str
```

the message for an error kind

### parse

Forwards [`regex.syntax.parse.parse`](syntax/parse.md#parse).

```mach
pub fun parse(a: *std.allocator.Allocator, pattern: View, flags: Flags, literal: bool) res[Ast, Error]
```

parse a pattern

names and unicode class names in the Ast borrow the pattern's bytes.

