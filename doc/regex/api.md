[regex](README.md) / **api**

# regex.api

compile a pattern once and search texts with it

a Regex owns its compiled program and its group names. searching needs
scratch sized for the program, held in a Cache the caller makes once and
reuses, so a search makes no allocation. a cache belongs to the Regex it
was made for. positions are byte offsets into the text, which is utf-8.

Source: [`src/api.mach`](../../src/api.mach)

Uses types from [`regex.exec.backtrack`](exec/backtrack.md), [`regex.exec.dfa`](exec/dfa.md), [`regex.exec.onepass`](exec/onepass.md), [`regex.exec.pikevm`](exec/pikevm.md), [`regex.exec.shape`](exec/shape.md).

| Type | | |
| :--- | :--- | :--- |
| [`Options`](#options) | `rec` | how a pattern is compiled |
| [`Match`](#match) | `rec` | a match's bounds |
| [`Regex`](#regex) | `rec` | a compiled pattern |
| [`Cache`](#cache) | `rec` | the scratch of searching with one Regex |
| [`Iter`](#iter) | `rec` | where a search for successive matches has reached |
| [`Plan`](#plan) | `rec` | how searches with a Regex run, for a debug dump |

| Functions | |
| :--- | :--- |
| [`compile`](#compile) | compile a pattern with the default options |
| [`compile_with`](#compile_with) | compile a pattern with options |
| [`dnit`](#dnit) | release a Regex |
| [`error_text`](#error_text) | the message for a compile error |
| [`cache`](#cache-1) | make the scratch for searching with a Regex |
| [`cache_dnit`](#cache_dnit) | release a Cache |
| [`group_count`](#group_count) | the number of capturing groups, not counting the whole match |
| [`slot_count`](#slot_count) | the capture slots a captures call fills, two per group and two for the match |
| [`group_name`](#group_name) | a group's name |
| [`group_index`](#group_index) | the index of a named group |
| [`plan`](#plan-1) | how searches with a Regex run |
| [`is_match`](#is_match) | whether the Regex matches anywhere in a text |
| [`reach`](#reach) | where a search first knows there is a match at or after an offset |
| [`find`](#find) | the leftmost match at or after an offset |
| [`captures`](#captures) | the leftmost match at or after an offset, with every group's bounds |
| [`iter`](#iter-1) | a search for successive matches from the start of a text |
| [`next`](#next) | the next match of a successive search, as Go's FindAll gives them |
| [`quote`](#quote) | append a text with every metacharacter escaped, so it compiles to a pattern that matches exactly that text |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `usize` | `0xFFFFFFFFFFFFFFFF` | a capture slot for a group that took no part in the match |

## Types

### Options

```mach
pub rec Options {
    case_insensitive: bool;
    multi_line:       bool;
    dot_all:          bool;
    ungreedy:         bool;
    longest:          bool;
    literal:          bool;
    lines:            bool;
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
| `lines` | `bool` | each line is a text of its own, so ^ \\A $ and \\z are its ends and no match reads a newline: the first match from a position is the one that searching each line in turn from there finds |

### Match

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

### Regex

```mach
pub rec Regex {
    a:       *std.allocator.Allocator;
    prog:    Prog;
    rev:     Prog;
    names:   Vector[u8];
    offsets: Vector[usize];
    longest: bool;
    onepass: regex.exec.onepass.OnePass;
    shape:   regex.exec.shape.Shape;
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
| `shape` | `regex.exec.shape.Shape` | where its matches fix their length and capture slots |

### Cache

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

### Iter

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

### Plan

```mach
pub rec Plan {
    bounds: str;
    groups: str;
    skip:   str;
    scan:   str;
}
```

how searches with a Regex run, for a debug dump

| Field | Type | |
| :--- | :--- | :--- |
| `bounds` | `str` | how a match's bounds are found |
| `groups` | `str` | how its groups are found |
| `skip` | `str` | what a search with no thread alive skips ahead to |
| `scan` | `str` | how it scans for that |

## Functions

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

### dnit

```mach
pub fun dnit(re: *Regex)
```

release a Regex

| Parameter | |
| :--- | :--- |
| `re` | the Regex |

### error_text

```mach
pub fun error_text(e: Error) str
```

the message for a compile error

| Parameter | |
| :--- | :--- |
| `e` | the error |
| **returns** | a lowercase description, as RE2 words it |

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

### cache_dnit

```mach
pub fun cache_dnit(c: *Cache)
```

release a Cache

| Parameter | |
| :--- | :--- |
| `c` | the Cache |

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

### plan

```mach
pub fun plan(re: *Regex) Plan
```

how searches with a Regex run

the bounds come from the forward dfa alone when every match has one length,
else from it anchored at each candidate when every match begins at one, else
from the forward and backward dfas. the groups come from fixed offsets
from the bounds when the shape fixes every slot, else from the one-pass
engine, else from the backtracker or the pike vm over the bounds.

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| **returns** | the plan |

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

### reach

```mach
pub fun reach(re: *Regex, c: *Cache, text: View, from: usize) opt[usize]
```

where a search first knows there is a match at or after an offset

it stops there, so it reads no further than find does and does not look for where the match
begins. with the lines option it is within the first line that has a match, which is
all a search for lines needs.

| Parameter | |
| :--- | :--- |
| `re` | the Regex |
| `c` | a Cache made for it |
| `text` | the text |
| `from` | where to begin, moved forward to a code point boundary |
| **returns** | the end of a match, no later than the leftmost match ends, or none when there is none |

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

### iter

```mach
pub fun iter() Iter
```

a search for successive matches from the start of a text

| Parameter | |
| :--- | :--- |
| **returns** | the Iter |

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

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `Error` | `rec` | [`regex.syntax.errors.Error`](syntax/errors.md#error) | a syntax error |
| `Kind` | `tag` | [`regex.syntax.errors.Kind`](syntax/errors.md#kind) | the kind of a syntax error |

