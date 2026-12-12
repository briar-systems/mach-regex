[regex](../README.md) / **compile**

# regex.compile

compiling a parsed pattern to the byte program every engine runs

the program is the contract between the compiler and the matching engines:
instructions over bytes with explicit successors, code points as utf-8
sequences, and capture slots two per group.

The directory's root module is [`regex.compile`](../compile.md).

| Module | |
| :--- | :--- |
| [`compiler`](compiler.md) | compile an Ast to a byte program |
| [`literals`](literals.md) | how a search skips ahead: the needles read off the byte program, with folding spelled out, and the fingerprint scanned for |
| [`program`](program.md) | a compiled program: instructions over bytes with explicit successors |
| [`ranges`](ranges.md) | sets of code points as sorted, disjoint ranges |
| [`utf8`](utf8.md) | code point ranges as utf-8 byte sequences |

