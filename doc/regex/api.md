[regex](README.md) / **api**

# regex.api

compile a pattern once and search texts with it

a Regex owns its compiled program and its group names. searching needs
scratch sized for the program, held in a Cache the caller makes once and
reuses, so a search makes no allocation. a cache belongs to the Regex it
was made for. positions are byte offsets into the text, which is utf-8.

Source: [`src/api.mach`](../../src/api.mach)

Uses types from [`regex.exec.backtrack`](exec/backtrack.md), [`regex.exec.dfa`](exec/dfa.md), [`regex.exec.onepass`](exec/onepass.md), [`regex.exec.pikevm`](exec/pikevm.md).

| Type | | |
| :--- | :--- | :--- |
| [`Options`](#options) | `rec` | how a pattern is compiled |
| [`Match`](#match) | `rec` | a match's bounds |
| [`Regex`](#regex) | `rec` | a compiled pattern |
| [`Cache`](#cache-1) | `rec` | the scratch of searching with one Regex |
| [`Iter`](#iter) | `rec` | where a search for successive matches has reached |

| On `Options` | |
| :--- | :--- |
| [`compile_with`](#compile_with) | compile a pattern with options |

| On `Regex` | |
| :--- | :--- |
| [`compile`](#compile) | compile a pattern with the default options |
| [`dnit`](#dnit) | release a Regex |
| [`cache`](#cache) | make the scratch for searching with a Regex |
| [`group_count`](#group_count) | the number of capturing groups, not counting the whole match |
| [`slot_count`](#slot_count) | the capture slots a captures call fills, two per group and two for the match |
| [`group_name`](#group_name) | a group's name |
| [`group_index`](#group_index) | the index of a named group |
| [`is_match`](#is_match) | whether the Regex matches anywhere in a text |
| [`find`](#find) | the leftmost match at or after an offset |
| [`captures`](#captures) | the leftmost match at or after an offset, with every group's bounds |
| [`next`](#next) | the next match of a successive search, as Go's FindAll gives them |

| On `Cache` | |
| :--- | :--- |
| [`cache_dnit`](#cache_dnit) | release a Cache |

| On `Iter` | |
| :--- | :--- |
| [`iter`](#iter-1) | a search for successive matches from the start of a text |

| Functions | |
| :--- | :--- |
| [`error_text`](#error_text) | the message for a compile error |
| [`quote`](#quote) | append a text with every metacharacter escaped, so it compiles to a pattern that matches exactly that text |

| Constants | |
| :--- | :--- |
| [`NONE`](#constants) | a capture slot for a group that took no part in the match |

---

## Options

```mach
pub rec Options {
    case_insensitive: bool;
    multi_line:       bool;
    dot_all:          bool;
    ungreedy:         bool;
    longest:          bool;
    literal:          bool;
}
```

how a pattern is compiled

| Field | Type | |
| :--- | :--- | :--- |
| `case_insensitive` | `bool` | letters match in any case, as (?i) |
| `multi_line` | `bool` | ^ and $ match at line boundaries, as (?m) |
| `dot_all` | `bool` | . matches a newline, as (?s) |
| `ungreedy` | `bool` | repetition prefers fewer, as (?U) |
| `longest` | `bool` | leftmost-longest matching rather than leftmost-first |
| `literal` | `bool` | the pattern is literal text with no operators |

### compile_with

```mach
pub fun compile_with(a: *std.allocator.Allocator, pattern: View, o: Options) res[Regex, Error]
```

compile a pattern with options

| Parameter | |
| :--- | :--- |
| `a` | the allocator the Regex lives in |
| `pattern` | the pattern's utf-8 |
| `o` | how to compile it |
| **returns** | the Regex, or the first error in the pattern |

## Match

```mach
pub rec Match {
    start: usize;
    end:   usize;
}
```

a match's bounds

| Field | Type | |
| :--- | :--- | :--- |
| `start` | `usize` | the offset of its first byte |
| `end` | `usize` | the offset just past its last byte |

## Regex

```mach
pub rec Regex {
    a:       *std.allocator.Allocator;
    prog:    Prog;
    rev:     Prog;
    names:   Vector[u8];
    offsets: Vector[usize];
    longest: bool;
    onepass: regex.exec.onepass.OnePass;
}
```

a compiled pattern

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `*std.allocator.Allocator` | the allocator it lives in |
| `prog` | `Prog` | its program |
| `rev` | `Prog` | its program read backward, for finding where a match begins |
| `names` | `Vector[u8]` | the bytes of every group name, one after another |
| `offsets` | `Vector[usize]` | where each group's name starts in names, one more than the groups |
| `longest` | `bool` | it matches leftmost-longest |
| `onepass` | `regex.exec.onepass.OnePass` | its one-pass table, ready when the program is one-pass |

### compile

```mach
pub fun compile(a: *std.allocator.Allocator, pattern: View) res[Regex, Error]
```

compile a pattern with the default options

| Parameter | |
| :--- | :--- |
| `a` | the allocator the Regex lives in |
| `pattern` | the pattern's utf-8 |
| **returns** | the Regex, or the first error in the pattern |

### dnit

```mach
pub fun dnit(re: *Regex)
```

release a Regex

| Parameter | |
| :--- | :--- |
| `re` | the Regex |

### cache

```mach
pub fun cache(a: *std.allocator.Allocator, re: *Regex) res[Cache, Error]
```

make the scratch for searching with a Regex

| Parameter | |
| :--- | :--- |
| `a` | the allocator the scratch lives in |
| `re` | the Regex it serves |
| **returns** | the Cache, or the memory error |

### group_count

```mach
pub fun group_count(re: *Regex) usize
```

the number of capturing groups, not counting the whole match

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| **returns** | how many groups it captures |

### slot_count

```mach
pub fun slot_count(re: *Regex) usize
```

the capture slots a captures call fills, two per group and two for the match

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| **returns** | the number of slots |

### group_name

```mach
pub fun group_name(re: *Regex, index: usize) View
```

a group's name

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| `index` | the group, from 1 |
| **returns** | its name, empty for an unnamed group or an index out of range |

### group_index

```mach
pub fun group_index(re: *Regex, name: View) opt[usize]
```

the index of a named group

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| `name` | the name |
| **returns** | the group's index, or none when no group has that name |

### is_match

```mach
pub fun is_match(re: *Regex, c: *Cache, text: View) bool
```

whether the Regex matches anywhere in a text

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| `c` | a Cache made for it |
| `text` | the text |
| **returns** | whether there is a match |

### find

```mach
pub fun find(re: *Regex, c: *Cache, text: View, from: usize) opt[Match]
```

the leftmost match at or after an offset

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| `c` | a Cache made for it |
| `text` | the text |
| `from` | where to begin, moved forward to a code point boundary |
| **returns** | the match, or none |

### captures

```mach
pub fun captures(re: *Regex, c: *Cache, text: View, from: usize, slots: *usize) bool
```

the leftmost match at or after an offset, with every group's bounds

slots holds slot_count(re) offsets: slot 2n is group n's start and 2n+1 its
end, group 0 being the whole match, and NONE for a group that took no part.

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| `c` | a Cache made for it |
| `text` | the text |
| `from` | where to begin, moved forward to a code point boundary |
| `slots` | where the offsets go, slot_count(re) of them |
| **returns** | whether there is a match |

### next

```mach
pub fun next(re: *Regex, c: *Cache, text: View, it: *Iter) opt[Match]
```

the next match of a successive search, as Go's FindAll gives them

an empty match directly after the previous match is skipped, and after an
empty match the search moves on by one code point.

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| `c` | a Cache made for it |
| `text` | the text |
| `it` | where the search has reached |
| **returns** | the match, or none when there are no more |

## Cache

```mach
pub rec Cache {
    vm:  regex.exec.pikevm.Cache;
    bt:  regex.exec.backtrack.Cache;
    one: regex.exec.onepass.Cache;
    fwd: regex.exec.dfa.Dfa;
    bwd: regex.exec.dfa.Dfa;
}
```

the scratch of searching with one Regex

| Field | Type | |
| :--- | :--- | :--- |
| `vm` | `regex.exec.pikevm.Cache` | the pike vm's scratch |
| `bt` | `regex.exec.backtrack.Cache` | the bounded backtracker's scratch |
| `one` | `regex.exec.onepass.Cache` | the one-pass engine's scratch |
| `fwd` | `regex.exec.dfa.Dfa` | the lazy dfa that finds where a match ends |
| `bwd` | `regex.exec.dfa.Dfa` | the lazy dfa that finds where it begins |

### cache_dnit

```mach
pub fun cache_dnit(c: *Cache)
```

release a Cache

| Parameter | |
| :--- | :--- |
| `c` | the Cache |

## Iter

```mach
pub rec Iter {
    from: usize;
    last: usize;
}
```

where a search for successive matches has reached

| Field | Type | |
| :--- | :--- | :--- |
| `from` | `usize` | where the next search begins |
| `last` | `usize` | where the previous match ended, NONE before the first |

### iter

```mach
pub fun iter() Iter
```

a search for successive matches from the start of a text

| Parameter | |
| :--- | :--- |
| **returns** | the Iter |

## Functions

### error_text

```mach
pub fun error_text(e: Error) str
```

the message for a compile error

| Parameter | |
| :--- | :--- |
| `e` | the error |
| **returns** | a lowercase description, as RE2 words it |

### quote

```mach
pub fun quote(text: View, out: *Vector[u8]) bool
```

append a text with every metacharacter escaped, so it compiles to a pattern
that matches exactly that text

| Parameter | |
| :--- | :--- |
| `text` | the text |
| `out` | where the escaped text is appended |
| **returns** | false when the allocator refuses |

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `usize` | `0xFFFFFFFFFFFFFFFF` | a capture slot for a group that took no part in the match |

