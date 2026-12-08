[regex](../README.md) / [exec](README.md) / **backtrack**

# regex.exec.backtrack

the bounded backtracker: the program depth first, each state entered once

a search follows the program's paths from each start in priority order, as a
backtracking matcher does, but marks every instruction and position it
enters in a bitset and never enters one twice. what follows a state depends
only on the state, so a state already entered can add nothing, and a search
takes time proportional to the program times the span, whatever the pattern.
the bitset holds one bit per state and the stack cannot grow, so the
backtracker applies only when the program's instructions times the span plus
one fit CAPACITY and the worst case of its frames fits STACK. it gives
exactly what the pike vm gives for the same arguments, captures included,
under leftmost-first and leftmost-longest. all scratch is in a Cache sized
when it is made, so a search makes no allocation.

Source: [`src/exec/backtrack.mach`](../../../src/exec/backtrack.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Cache`](#cache) | `rec` | the scratch of a search, sized for one program |

| On `Cache` | |
| :--- | :--- |
| [`fits`](#fits) | whether a search over a span fits the bitset and the stack |
| [`init`](#init) | make the scratch for searching a program |
| [`dnit`](#dnit) | release a cache's scratch |
| [`search`](#search) | search a text for the program's match, as the pike vm does |
| [`search_within`](#search_within) | search a text for the program's match, reading no byte at or past limit |

| Constants | |
| :--- | :--- |
| [`NONE`](#constants) | a capture slot no path has set |
| [`CAPACITY`](#constants) | the most states, instructions times positions, a search may cover, as in RE2's bitstate |
| [`STACK`](#constants) | the most frames a cache's stack holds, 128 KiB of them |

---

## Cache

```mach
pub rec Cache {
    visited:   Vector[u64];
    stack:     Vector[Frame];
    slots:     Vector[usize];
    best:      Vector[usize];
    size:      usize;
    positions: usize;
}
```

the scratch of a search, sized for one program

| Field | Type | |
| :--- | :--- | :--- |
| `visited` | `Vector[u64]` | one bit per state, instruction major |
| `stack` | `Vector[Frame]` | the pending frames |
| `slots` | `Vector[usize]` | the slots of the path being followed |
| `best` | `Vector[usize]` | the slots of the longest match so far |
| `size` | `usize` | the program's instruction count it was sized for |
| `positions` | `usize` | the most positions a search may cover, the span plus one |

### fits

```mach
pub fun fits(c: *Cache, span: usize) bool
```

whether a search over a span fits the bitset and the stack

| Parameter | |
| :--- | :--- |
| `c` | a cache made for the program |
| `span` | the bytes from the search's start to the end of the text |
| **returns** | whether the backtracker can search it |

### init

```mach
pub fun init(a: *std.allocator.Allocator, p: *Prog, c: *Cache) bool
```

make the scratch for searching a program

| Parameter | |
| :--- | :--- |
| `a` | the allocator the scratch lives in |
| `p` | the program |
| `c` | the cache to fill |
| **returns** | false when the allocator refuses, leaving nothing held |

### dnit

```mach
pub fun dnit(c: *Cache)
```

release a cache's scratch

| Parameter | |
| :--- | :--- |
| `c` | the cache |

### search

```mach
pub fun search(p: *Prog, c: *Cache, text: View, start: usize, anchored: bool, longest: bool, active: usize, out: *usize) bool
```

search a text for the program's match, as the pike vm does

the arguments and the result are the pike vm's, and so is the match. the
search must fit: fits(c, text.len - start).

| Parameter | |
| :--- | :--- |
| `p` | the program |
| `c` | scratch sized for the program |
| `text` | the text |
| `start` | where the search begins, a code point boundary |
| `anchored` | a match must begin at start |
| `longest` | leftmost-longest rather than leftmost-first |
| `active` | how many slots to record, at least 2 and at most the program's |
| `out` | where the slots of the match go, active of them |
| **returns** | whether there is a match |

### search_within

```mach
pub fun search_within(p: *Prog, c: *Cache, text: View, start: usize, limit: usize, anchored: bool, longest: bool, active: usize, out: *usize) bool
```

search a text for the program's match, reading no byte at or past limit

assertions still see the whole text, so a match known to end by limit is
found with the same groups, as when the lazy dfas have found its bounds. the
search must fit: fits(c, limit - start).

| Parameter | |
| :--- | :--- |
| `p` | the program |
| `c` | scratch sized for the program |
| `text` | the text |
| `start` | where the search begins, a code point boundary |
| `limit` | where reading stops, at most the text's length |
| `anchored` | a match must begin at start |
| `longest` | leftmost-longest rather than leftmost-first |
| `active` | how many slots to record, at least 2 and at most the program's |
| `out` | where the slots of the match go, active of them |
| **returns** | whether there is a match |

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `usize` | `0xFFFFFFFFFFFFFFFF` | a capture slot no path has set |
| `CAPACITY` | `usize` | `256 * 1024` | the most states, instructions times positions, a search may cover, as in RE2's bitstate |
| `STACK` | `usize` | `16 * 1024` | the most frames a cache's stack holds, 128 KiB of them |

