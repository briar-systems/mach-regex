[regex](../README.md) / [exec](README.md) / **dfa**

# regex.exec.dfa

a lazy dfa: the program's threads determinized as a search needs them

a state is the list of instructions threads wait at, in the order the pike vm
would rank them, with the context of the byte behind the position where the
program's assertions read it, whether new threads may still start, and
whether a match ended just before the byte that led to it. the closure of a
state is taken only when the next byte is known, so every assertion and the
code point boundary where new threads start is decided exactly, and each
transition, once computed, is a table lookup by the byte's class.

leftmost-first keeps a state's list in priority order and cuts every thread
after a match. leftmost-longest separates threads by where they started with
marks, and a match cuts the threads that started later, as RE2 does. reading
backward, a state is a plain set, and every position where a match can begin
is reported.

states live in an arena sized from the program when the dfa is made, so a
search allocates nothing. a full arena is cleared and the search goes on
from the state it was in. one that fills again before the search has read ten
bytes for each state it holds gives up, and the caller searches another way.

Source: [`src/exec/dfa.mach`](../../../src/exec/dfa.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Kind`](#kind) | `tag` | how threads are ranked |
| [`Outcome`](#outcome) | `tag` | what a search found |
| [`Dfa`](#dfa) | `rec` | a lazy dfa for one program, and the scratch it searches in |

| Functions | |
| :--- | :--- |
| [`init`](#init) | make a lazy dfa for a program |
| [`dnit`](#dnit) | release a dfa's arena and scratch |
| [`forward`](#forward) | search forward for where the leftmost match ends |
| [`anchored`](#anchored) | search forward for where the match beginning exactly at a position ends |
| [`backward`](#backward) | search backward from where a match ends for the earliest position it can begin |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `usize` | `0xFFFFFFFFFFFFFFFF` | no position |
| `BUDGET` | `usize` | `2097152` | the most memory one dfa's arena takes |

## Types

### Kind

```mach
pub tag Kind: u8 {
    first;
    longest;
    all;
}
```

how threads are ranked

| Case | Payload | |
| :--- | :--- | :--- |
| `first` |  | leftmost-first, a match cuts every thread after it |
| `longest` |  | leftmost-longest, a match cuts the threads that started after it |
| `all` |  | every match counts and nothing is cut |

### Outcome

```mach
pub tag Outcome: u8 {
    none;
    found: usize;
    gave_up;
}
```

what a search found

| Case | Payload | |
| :--- | :--- | :--- |
| `none` |  | no match |
| `found` | `usize` | the position a match ends at reading forward, or begins at reading backward |
| `gave_up` |  | the arena filled too often, and the search must be made another way |

### Dfa

```mach
pub rec Dfa {
    kind:     Kind;
    backward: bool;
    stride:   usize;
    need:     u32;
    cap:      usize;
    count:    usize;
    trans:    Vector[u32];
    lists:    Vector[u32];
    lens:     Vector[u32];
    flags:    Vector[u32];
    hashes:   Vector[u32];
    pool:     Vector[u32];
    used:     usize;
    table:    Vector[u32];
    starts:   [32]u32;
    q:        Vector[u32];
    qlen:     usize;
    at_q:     Vector[u32];
    stack:    Vector[u32];
    out:      Vector[u32];
    olen:     usize;
    at_out:   Vector[u32];
    held:     Vector[u32];
    stops:    Vector[u8];
    cleared:  bool;
    since:    usize;
}
```

a lazy dfa for one program, and the scratch it searches in

| Field | Type | |
| :--- | :--- | :--- |
| `kind` | `Kind` | how threads are ranked |
| `backward` | `bool` | the program reads the text right to left |
| `stride` | `usize` | transitions per state, one per byte class and one for the edge of the text |
| `need` | `u32` | the context flags the program's assertions read |
| `cap` | `usize` | the most states the arena holds |
| `count` | `usize` | states in use |
| `trans` | `Vector[u32]` | each state's row of transitions, tagged, UNKNOWN where not yet computed |
| `lists` | `Vector[u32]` | where each state's list begins in the pool |
| `lens` | `Vector[u32]` | each state's list length |
| `flags` | `Vector[u32]` | each state's flags |
| `hashes` | `Vector[u32]` | each state's hash |
| `pool` | `Vector[u32]` | the states' lists |
| `used` | `usize` | pool entries in use |
| `table` | `Vector[u32]` | states by hash, open addressed, a state's index plus one or 0 for none |
| `starts` | `[32]u32` | the start state for each context, tagged, UNKNOWN until made |
| `q` | `Vector[u32]` | the closure being taken, every instruction reached in order, with marks |
| `qlen` | `usize` | entries in q |
| `at_q` | `Vector[u32]` | where each instruction sits in q, meaningful only for members |
| `stack` | `Vector[u32]` | the closure's pending instructions |
| `out` | `Vector[u32]` | the list of the state a transition leads to |
| `olen` | `usize` | entries in out |
| `at_out` | `Vector[u32]` | where each instruction sits in out, meaningful only for members |
| `held` | `Vector[u32]` | the list of the current state, kept across a clearing |
| `stops` | `Vector[u8]` | per state and kind of byte behind, whether a backward search ending there matches, 0 until known |
| `cleared` | `bool` | whether the arena has been cleared in this search |
| `since` | `usize` | where the search was when it last cleared the arena |

## Functions

### init

```mach
pub fun init(a: *std.allocator.Allocator, p: *Prog, kind: Kind, backward: bool, d: *Dfa) bool
```

make a lazy dfa for a program

| Parameter | |
| :--- | :--- |
| `a` | the allocator the arena and scratch live in |
| `p` | the program |
| `kind` | how threads are ranked |
| `backward` | the program reads the text right to left |
| `d` | the dfa to fill |
| **returns** | false when the allocator refuses, leaving nothing held |

### dnit

```mach
pub fun dnit(d: *Dfa)
```

release a dfa's arena and scratch

| Parameter | |
| :--- | :--- |
| `d` | the dfa |

### forward

```mach
pub fun forward(d: *Dfa, p: *Prog, text: View, from: usize, earliest: bool) Outcome
```

search forward for where the leftmost match ends

| Parameter | |
| :--- | :--- |
| `d` | a forward dfa for the program |
| `p` | the program |
| `text` | the text |
| `from` | where matches may begin, a code point boundary |
| `earliest` | stop at the first match found, for a search that asks only whether one exists |
| **returns** | the end of the leftmost match, none, or gave_up |

### anchored

```mach
pub fun anchored(d: *Dfa, p: *Prog, text: View, at: usize, reach: *usize) Outcome
```

search forward for where the match beginning exactly at a position ends

| Parameter | |
| :--- | :--- |
| `d` | a forward dfa for the program |
| `p` | the program |
| `text` | the text |
| `at` | where the match must begin, a code point boundary |
| `reach` | where the search stopped reading |
| **returns** | the end of the match, none, or gave_up |

### backward

```mach
pub fun backward(d: *Dfa, p: *Prog, text: View, from: usize, end: usize) Outcome
```

search backward from where a match ends for the earliest position it can begin

| Parameter | |
| :--- | :--- |
| `d` | a backward dfa for the reverse program |
| `p` | the reverse program |
| `text` | the text |
| `from` | the earliest position a match may begin |
| `end` | where the match ends |
| **returns** | the earliest start, none, or gave_up |

