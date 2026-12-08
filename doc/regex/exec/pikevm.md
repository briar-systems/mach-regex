[regex](../README.md) / [exec](README.md) / **pikevm**

# regex.exec.pikevm

the pike vm: every thread of the program in lockstep over the text

each position holds a list of threads, one per instruction at most, in
priority order, each with its own capture slots. a step moves every thread
that consumes a byte into the next position's list, where the empty-width
closure of each successor is followed at once. a list holds an instruction
once, so a search takes time proportional to the program times the text,
whatever the pattern. new threads start only at code point boundaries, and
only until a match is found. when no thread is alive and the program has a
required prefix or a small set of first bytes, the search jumps to the next
place a match could begin. leftmost-first cuts the threads after a match,
and leftmost-longest keeps them but drops any that started after it, as RE2
does. all scratch is in a Cache sized for the program, so a search makes
no allocation.

Source: [`src/exec/pikevm.mach`](../../../src/exec/pikevm.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Cache`](#cache) | `rec` | the scratch of a search, sized for one program |

| On `Cache` | |
| :--- | :--- |
| [`init`](#init) | make the scratch for searching a program |
| [`dnit`](#dnit) | release a cache's scratch |
| [`search`](#search) | search a text for the program's match |
| [`search_within`](#search_within) | search a text for the program's match, reading no byte at or past limit |

| Functions | |
| :--- | :--- |
| [`holds`](#holds) | whether an assertion holds at a position of the text |
| [`boundary`](#boundary) | whether a position does not split a utf-8 sequence |

| Constants | |
| :--- | :--- |
| [`NONE`](#constants) | a capture slot no thread has set |

---

## Cache

```mach
pub rec Cache {
    cur:    List;
    nxt:    List;
    stack:  Vector[Frame];
    depth:  usize;
    thread: Vector[usize];
    best:   Vector[usize];
    width:  usize;
    size:   usize;
    steps:  usize;
}
```

the scratch of a search, sized for one program

| Field | Type | |
| :--- | :--- | :--- |
| `cur` | `List` | the threads at this position |
| `nxt` | `List` | the threads at the next position |
| `stack` | `Vector[Frame]` | the closure's pending frames |
| `depth` | `usize` | how many frames are pending |
| `thread` | `Vector[usize]` | the slots of the thread being followed |
| `best` | `Vector[usize]` | the slots of the best match so far |
| `width` | `usize` | the slots per thread |
| `size` | `usize` | the program's instruction count it was sized for |
| `steps` | `usize` | how many positions the last search stepped threads through |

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

search a text for the program's match

the best match's slots are left in out, the first active of them, with
NONE for a group that took no part.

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
found with the same groups, as when the lazy dfas have found its bounds.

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

## Functions

### holds

```mach
pub fun holds(a: Assert, text: View, at: usize) bool
```

whether an assertion holds at a position of the text

| Parameter | |
| :--- | :--- |
| `a` | the assertion |
| `text` | the text |
| `at` | the position |
| **returns** | whether it holds there |

### boundary

```mach
pub fun boundary(text: View, at: usize) bool
```

whether a position does not split a utf-8 sequence

| Parameter | |
| :--- | :--- |
| `text` | the text |
| `at` | the position |
| **returns** | whether a code point may begin there |

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `usize` | `0xFFFFFFFFFFFFFFFF` | a capture slot no thread has set |

