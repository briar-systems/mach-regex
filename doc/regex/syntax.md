[regex](README.md) / **syntax**

# regex.syntax

the syntax of RE2 regular expressions: parsing a pattern into an Ast

the Ast is the contract between the parser and the compiler. it keeps unicode
class names symbolic, so resolving them against the unicode tables is the
compiler's work.

Source: [`src/syntax.mach`](../../src/syntax.mach)

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `Ast` | `rec` | [`regex.syntax.tree.Ast`](syntax/tree.md#ast) | a parsed pattern |
| `Capture` | `rec` | [`regex.syntax.tree.Capture`](syntax/tree.md#capture) | a capturing group |
| `Class` | `rec` | [`regex.syntax.tree.Class`](syntax/tree.md#class) | a character class |
| `Flags` | `rec` | [`regex.syntax.tree.Flags`](syntax/tree.md#flags) | the flags in force where a node was parsed |
| `Item` | `tag` | [`regex.syntax.tree.Item`](syntax/tree.md#item) | one member of a character class |
| `Literal` | `rec` | [`regex.syntax.tree.Literal`](syntax/tree.md#literal) | one code point to match |
| `Node` | `tag` | [`regex.syntax.tree.Node`](syntax/tree.md#node) | one node of a parsed pattern |
| `Range` | `rec` | [`regex.syntax.tree.Range`](syntax/tree.md#range) | a range of code points, both ends included |
| `Repeat` | `rec` | [`regex.syntax.tree.Repeat`](syntax/tree.md#repeat) | a repetition |
| `Set` | `rec` | [`regex.syntax.tree.Set`](syntax/tree.md#set) | a set of code point ranges within a class |
| `Span` | `rec` | [`regex.syntax.tree.Span`](syntax/tree.md#span) | a run of entries in one of the Ast's vectors |
| `Unicode` | `rec` | [`regex.syntax.tree.Unicode`](syntax/tree.md#unicode) | a unicode class named by \\p or \\P, resolved when the pattern is compiled |
| `UNBOUNDED` | `val` | [`regex.syntax.tree.UNBOUNDED`](syntax/tree.md#constants) | the most a repetition may take, standing for no upper bound |
| `dnit` | `fun` | [`regex.syntax.tree.dnit`](syntax/tree.md#dnit) | release everything an Ast holds |
| `groups` | `fun` | [`regex.syntax.tree.groups`](syntax/tree.md#groups) | the number of capturing groups, not counting the whole match |
| `Error` | `rec` | [`regex.syntax.errors.Error`](syntax/errors.md#error) | a syntax error |
| `Kind` | `tag` | [`regex.syntax.errors.Kind`](syntax/errors.md#kind) | the kind of a syntax error |
| `text` | `fun` | [`regex.syntax.errors.text`](syntax/errors.md#text) | the message for an error kind |
| `parse` | `fun` | [`regex.syntax.parse.parse`](syntax/parse.md#parse) | parse a pattern |

