[regex](../README.md) / [syntax](README.md) / **parse**

# regex.syntax.parse

parse RE2 syntax into an Ast

a recursive descent over the pattern's utf-8, alternation above
concatenation above repetition above atoms, with every error located at the
byte where its offending text begins. unicode class names stay symbolic, and
perl and posix classes resolve to ascii ranges here. nesting is bounded at
1000 groups and repetition bounds at 1000, as in RE2.

Source: [`src/syntax/parse.mach`](../../../src/syntax/parse.mach)

| Functions | |
| :--- | :--- |
| [`parse`](#parse) | parse a pattern |

---

## Functions

### parse

```mach
pub fun parse(a: *std.allocator.Allocator, pattern: View, flags: Flags, literal: bool) res[Ast, Error]
```

parse a pattern

names and unicode class names in the Ast borrow the pattern's bytes.

| Parameter | |
| :--- | :--- |
| `a` | the allocator the Ast grows in |
| `pattern` | the pattern's utf-8 |
| `flags` | the flags in force at the start |
| `literal` | the whole pattern is literal text, with no operators |
| **returns** | the Ast, or the first error |

