[regex](../README.md) / [syntax](README.md) / **tree**

# regex.syntax.tree

the abstract syntax of a parsed pattern

nodes live in one vector and refer to each other by index, so an Ast is a
handful of flat vectors with no pointers between nodes. the children of a
concatenation or an alternation are a span of the kids vector, a class's
members are a span of the items vector, and a set's ranges a span of the
ranges vector. names and unicode class names borrow the pattern's bytes, so
the pattern outlives the Ast that was parsed from it.

Source: [`src/syntax/tree.mach`](../../../src/syntax/tree.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Flags`](#flags) | `rec` | the flags in force where a node was parsed |
| [`Range`](#range) | `rec` | a range of code points, both ends included |
| [`Span`](#span) | `rec` | a run of entries in one of the Ast's vectors |
| [`Literal`](#literal) | `rec` | one code point to match |
| [`Unicode`](#unicode) | `rec` | a unicode class named by \\p or \\P, resolved when the pattern is compiled |
| [`Set`](#set) | `rec` | a set of code point ranges within a class |
| [`Item`](#item) | `tag` | one member of a character class |
| [`Class`](#class) | `rec` | a character class |
| [`Capture`](#capture) | `rec` | a capturing group |
| [`Repeat`](#repeat) | `rec` | a repetition |
| [`Node`](#node) | `tag` | one node of a parsed pattern |
| [`Ast`](#ast) | `rec` | a parsed pattern |

| Functions | |
| :--- | :--- |
| [`init`](#init) | an empty Ast drawing on an allocator |
| [`dnit`](#dnit) | release everything an Ast holds |
| [`groups`](#groups) | the number of capturing groups, not counting the whole match |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `UNBOUNDED` | `u32` | `0xFFFFFFFF` | the most a repetition may take, standing for no upper bound |

## Types

### Flags

```mach
pub rec Flags {
    fold:      bool;
    multiline: bool;
    dotnl:     bool;
    ungreedy:  bool;
}
```

the flags in force where a node was parsed

| Field | Type | |
| :--- | :--- | :--- |
| `fold` | `bool` | letters match in any case, (?i) |
| `multiline` | `bool` | ^ and $ match at line boundaries, (?m) |
| `dotnl` | `bool` | . matches a newline, (?s) |
| `ungreedy` | `bool` | repetition prefers fewer, (?U) |

### Range

```mach
pub rec Range {
    lo: u32;
    hi: u32;
}
```

a range of code points, both ends included

| Field | Type | |
| :--- | :--- | :--- |
| `lo` | `u32` | the first code point |
| `hi` | `u32` | the last code point |

### Span

```mach
pub rec Span {
    start: usize;
    len:   usize;
}
```

a run of entries in one of the Ast's vectors

| Field | Type | |
| :--- | :--- | :--- |
| `start` | `usize` | index of the first entry |
| `len` | `usize` | number of entries |

### Literal

```mach
pub rec Literal {
    cp:   u32;
    fold: bool;
}
```

one code point to match

| Field | Type | |
| :--- | :--- | :--- |
| `cp` | `u32` | the code point |
| `fold` | `bool` | it matches in any case |

### Unicode

```mach
pub rec Unicode {
    name:    View;
    negated: bool;
    offset:  usize;
}
```

a unicode class named by \\p or \\P, resolved when the pattern is compiled

| Field | Type | |
| :--- | :--- | :--- |
| `name` | `View` | the class name as written, borrowed from the pattern |
| `negated` | `bool` | it matches every code point outside the class |
| `offset` | `usize` | where the escape begins in the pattern, for an unknown name |

### Set

```mach
pub rec Set {
    ranges:  Span;
    negated: bool;
}
```

a set of code point ranges within a class

| Field | Type | |
| :--- | :--- | :--- |
| `ranges` | `Span` | span of the Ast's ranges |
| `negated` | `bool` | it stands for every code point outside its ranges |

### Item

```mach
pub tag Item: u8 {
    set:     Set;
    unicode: Unicode;
}
```

one member of a character class

a negated member is folded before it is negated, as RE2 does, so (?i)\\W
excludes every case variant of a word character.

| Case | Payload | |
| :--- | :--- | :--- |
| `set` | `Set` | ranges given literally or by a perl or posix class |
| `unicode` | `Unicode` | a unicode class |

### Class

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

| Field | Type | |
| :--- | :--- | :--- |
| `items` | `Span` | span of the Ast's items |
| `negated` | `bool` | it matches every code point outside the union |
| `fold` | `bool` | letters match in any case |

### Capture

```mach
pub rec Capture {
    index: u32;
    name:  View;
    sub:   usize;
}
```

a capturing group

| Field | Type | |
| :--- | :--- | :--- |
| `index` | `u32` | its number, counting open parentheses from 1 |
| `name` | `View` | its name, empty for an unnamed group |
| `sub` | `usize` | the node it captures |

### Repeat

```mach
pub rec Repeat {
    sub:    usize;
    min:    u32;
    max:    u32;
    greedy: bool;
}
```

a repetition

| Field | Type | |
| :--- | :--- | :--- |
| `sub` | `usize` | the node repeated |
| `min` | `u32` | the fewest repetitions |
| `max` | `u32` | the most repetitions, UNBOUNDED for no limit |
| `greedy` | `bool` | it prefers more repetitions to fewer |

### Node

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

| Case | Payload | |
| :--- | :--- | :--- |
| `empty` |  | matches the empty string |
| `literal` | `Literal` | one code point |
| `class` | `usize` | a character class, by index into the Ast's classes |
| `any` |  | any code point, a newline included |
| `any_but_newline` |  | any code point but a newline |
| `begin_line` |  | the start of the text or of a line, ^ under (?m) |
| `end_line` |  | the end of the text or of a line, $ under (?m) |
| `begin_text` |  | the start of the text, ^ or \\A |
| `end_text` |  | the end of the text, $ or \\z |
| `word_boundary` |  | an ascii word boundary, \\b |
| `not_word_boundary` |  | not an ascii word boundary, \\B |
| `capture` | `Capture` | a capturing group |
| `repeat` | `Repeat` | a repetition |
| `concat` | `Span` | its children in sequence, a span of the Ast's kids |
| `alternate` | `Span` | any one of its children, preferring earlier ones |

### Ast

```mach
pub rec Ast {
    nodes:   Vector[Node];
    kids:    Vector[usize];
    classes: Vector[Class];
    items:   Vector[Item];
    ranges:  Vector[Range];
    names:   Vector[View];
    root:    usize;
    lines:   bool;
}
```

a parsed pattern

| Field | Type | |
| :--- | :--- | :--- |
| `nodes` | `Vector[Node]` | every node, the root among them |
| `kids` | `Vector[usize]` | the children of concatenations and alternations |
| `classes` | `Vector[Class]` | every character class |
| `items` | `Vector[Item]` | the members of every class |
| `ranges` | `Vector[Range]` | the ranges of every set |
| `names` | `Vector[View]` | each group's name by index, empty for unnamed and for index 0 |
| `root` | `usize` | the index of the root node |
| `lines` | `bool` | each line of what is searched is a text of its own: a match is within one, and the start and end of the text are those of its line |

## Functions

### init

```mach
pub fun init(a: *std.allocator.Allocator) Ast
```

an empty Ast drawing on an allocator

| Parameter | |
| :--- | :--- |
| `a` | the allocator its vectors grow in |
| **returns** | the Ast, owning nothing until it grows |

### dnit

```mach
pub fun dnit(ast: *Ast)
```

release everything an Ast holds

| Parameter | |
| :--- | :--- |
| `ast` | the Ast to release |

### groups

```mach
pub fun groups(ast: *Ast) usize
```

the number of capturing groups, not counting the whole match

| Parameter | |
| :--- | :--- |
| `ast` | the parsed pattern |
| **returns** | how many groups it captures |

