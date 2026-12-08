[regex](../README.md) / [compile](README.md) / **compiler**

# regex.compile.compiler

compile an Ast to a byte program

the tree is compiled right to left, each node given its continuation, so a
node's instructions are emitted after everything that follows them and name
it directly. a class becomes the utf-8 sequences of its code points, built
into a trie whose states are sparse instructions, with identical one-range
tails shared through a cache. repetition expands to RE2's shapes, and a star
over a subexpression that can match empty is compiled as (x+)?, as RE2 does,
so the priority order within the loop stays right.

Source: [`src/compile/compiler.mach`](../../../src/compile/compiler.mach)

Uses types from [`regex.syntax`](../syntax.md).

| Functions | |
| :--- | :--- |
| [`compile`](#compile) | compile an Ast to a program |
| [`reverse`](#reverse) | compile an Ast to a program that reads the text right to left |

| Constants | |
| :--- | :--- |
| [`MAX_INSTS`](#constants) | the most instructions a program may hold |

---

## Functions

### compile

```mach
pub fun compile(a: *std.allocator.Allocator, tree: *regex.syntax.Ast) res[Prog, regex.syntax.Error]
```

compile an Ast to a program

| Parameter | |
| :--- | :--- |
| `a` | the allocator the program grows in |
| `tree` | the Ast, whose unicode class names are resolved here |
| **returns** | the program, or the first error |

### reverse

```mach
pub fun reverse(a: *std.allocator.Allocator, tree: *regex.syntax.Ast) res[Prog, regex.syntax.Error]
```

compile an Ast to a program that reads the text right to left

it accepts a text reversed exactly when the forward program accepts the text,
so run backward from where a match ends, it finds where the match can begin.
it records no captures and has no prefix.

| Parameter | |
| :--- | :--- |
| `a` | the allocator the program grows in |
| `tree` | the Ast, whose unicode class names are resolved here |
| **returns** | the program, or the first error |

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MAX_INSTS` | `usize` | `1048576` | the most instructions a program may hold |

