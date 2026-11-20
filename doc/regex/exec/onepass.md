[regex](../README.md) / [exec](README.md) / **onepass**

# regex.exec.onepass

the one-pass engine: captures in a single deterministic pass when anchored

a program is one-pass when, searched from a fixed start, at most one thread
is ever alive: from any instruction a byte continues along at most one path
of the empty-width closure, and at most one path reaches the match. such a
program is a table with a row per state, the instruction a byte leads to or
the start, and a column per byte class, each entry naming the next state,
the capture slots to record and the assertions that must hold on the way,
and a last column for the match. RE2 and Rust's regex-automata build the
same table. a search walks it one byte at a time with one set of slots, and
gives exactly what the pike vm gives anchored at the same start, under
leftmost-first and leftmost-longest alike. all scratch is in a Cache sized
for the program, so a search makes no allocation.

Source: [`src/exec/onepass.mach`](../../../src/exec/onepass.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Entry`](#entry) | `rec` | what a state does on one byte class, or on reaching the match |
| [`OnePass`](#onepass) | `rec` | a program's one-pass table |
| [`Cache`](#cache) | `rec` | the scratch of a search, sized for one program |

| On `OnePass` | |
| :--- | :--- |
| [`init`](#init) | an empty table drawing on an allocator |
| [`dnit`](#dnit) | release a table |
| [`build`](#build) | decide whether a program is one-pass and, when it is, build its table |
| [`search`](#search) | search a text for a match beginning exactly at start |

| On `Cache` | |
| :--- | :--- |
| [`cache`](#cache-1) | make the scratch for searching a program |
| [`cache_dnit`](#cache_dnit) | release a cache's scratch |

| Constants | |
| :--- | :--- |
| [`NONE`](#constants) | a capture slot no thread has set |
| [`MAX_SLOTS`](#constants) | the most capture slots a one-pass program has, one bit each in an Entry |
| [`MAX_BYTES`](#constants) | the most bytes a table takes before the program is left to the pike vm |

---

## Entry

```mach
pub rec Entry {
    next:  u32;
    looks: u8;
    after: bool;
    saves: u64;
}
```

what a state does on one byte class, or on reaching the match

| Field | Type | |
| :--- | :--- | :--- |
| `next` | `u32` | the state after the byte, DEAD for none, or in the match column MATCH |
| `looks` | `u8` | the assertions that must hold before the byte, one bit each |
| `after` | `bool` | the match is preferred to this byte, so leftmost-first stops at it |
| `saves` | `u64` | the capture slots recorded before the byte, one bit each |

## OnePass

```mach
pub rec OnePass {
    table:  Vector[Entry];
    stride: usize;
    ready:  bool;
}
```

a program's one-pass table

| Field | Type | |
| :--- | :--- | :--- |
| `table` | `Vector[Entry]` | the rows, stride entries each, state 0 first |
| `stride` | `usize` | the program's class count and one more for the match |
| `ready` | `bool` | the program is one-pass and the table is built |

### init

```mach
pub fun init(a: *std.allocator.Allocator) OnePass
```

an empty table drawing on an allocator

| Parameter | |
| :--- | :--- |
| `a` | the allocator its table grows in |
| **returns** | the table, not ready and owning nothing |

### dnit

```mach
pub fun dnit(op: *OnePass)
```

release a table

| Parameter | |
| :--- | :--- |
| `op` | the table |

### build

```mach
pub fun build(a: *std.allocator.Allocator, p: *Prog, op: *OnePass) res[bool, std.allocator.Error]
```

decide whether a program is one-pass and, when it is, build its table

a program with more than MAX_SLOTS slots, or whose table would take more
than MAX_BYTES, is left to the pike vm like one that is not one-pass.

| Parameter | |
| :--- | :--- |
| `a` | the allocator the analysis borrows scratch from |
| `p` | the program |
| `op` | a table made by init for the program, ready when this gives true |
| **returns** | whether the table is built, or the memory error |

### search

```mach
pub fun search(p: *Prog, op: *OnePass, c: *Cache, text: View, start: usize, longest: bool, active: usize, out: *usize) bool
```

search a text for a match beginning exactly at start

gives what pikevm.search gives anchored at start with the same arguments:
the match's slots in out, the first active of them, with NONE for a group
that took no part.

| Parameter | |
| :--- | :--- |
| `p` | the program |
| `op` | its table, ready |
| `c` | scratch sized for the program |
| `text` | the text |
| `start` | where the match must begin |
| `longest` | leftmost-longest rather than leftmost-first |
| `active` | how many slots to record, at least 2 and at most the program's |
| `out` | where the slots of the match go, active of them |
| **returns** | whether there is a match |

## Cache

```mach
pub rec Cache {
    thread: Vector[usize];
    best:   Vector[usize];
}
```

the scratch of a search, sized for one program

| Field | Type | |
| :--- | :--- | :--- |
| `thread` | `Vector[usize]` | the slots of the one thread |
| `best` | `Vector[usize]` | the slots of the best match so far |

### cache

```mach
pub fun cache(a: *std.allocator.Allocator, p: *Prog, c: *Cache) bool
```

make the scratch for searching a program

| Parameter | |
| :--- | :--- |
| `a` | the allocator the scratch lives in |
| `p` | the program |
| `c` | the cache to fill |
| **returns** | false when the allocator refuses, leaving nothing held |

### cache_dnit

```mach
pub fun cache_dnit(c: *Cache)
```

release a cache's scratch

| Parameter | |
| :--- | :--- |
| `c` | the cache |

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `usize` | `0xFFFFFFFFFFFFFFFF` | a capture slot no thread has set |
| `MAX_SLOTS` | `u32` | `64` | the most capture slots a one-pass program has, one bit each in an Entry |
| `MAX_BYTES` | `usize` | `1 << 20` | the most bytes a table takes before the program is left to the pike vm |

