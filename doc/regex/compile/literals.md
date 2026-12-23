[regex](../README.md) / [compile](README.md) / **literals**

# regex.compile.literals

how a search skips ahead: the needles read off the byte program, with folding spelled out, and the fingerprint scanned for

Source: [`src/compile/literals.mach`](../../../src/compile/literals.mach)

| Functions | |
| :--- | :--- |
| [`choose`](#choose) | choose how a search skips ahead, once the prefix, first bytes and inner literal are known |
| [`needle_at`](#needle_at) | whether a needle's bytes are at a position of a text |

---

## Functions

### choose

```mach
pub fun choose(p: *Prog, a: *std.allocator.Allocator) res[bool, std.allocator.Error]
```

choose how a search skips ahead, once the prefix, first bytes and inner literal are known

a required prefix is the surest, then the needles, then the first bytes and
last the inner literal, which only finds the line a match lies within, so only when no
match spans two. an inner literal not skipped to is what a text is first looked through for.

| Parameter | |
| :--- | :--- |
| `p` | the program |
| `a` | the allocator the paths are followed in |
| **returns** | whether it skips, or an allocation failure |

### needle_at

```mach
pub fun needle_at(n: *Needle, data: *u8, len: usize, at: usize) bool
```

whether a needle's bytes are at a position of a text

| Parameter | |
| :--- | :--- |
| `n` | the needle |
| `data` | the text's bytes |
| `len` | the text's length |
| `at` | the position |
| **returns** | whether every offset's byte is in its set |

