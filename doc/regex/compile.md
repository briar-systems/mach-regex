[regex](README.md) / **compile**

# regex.compile

compiling a parsed pattern to the byte program every engine runs

the program is the contract between the compiler and the matching engines:
instructions over bytes with explicit successors, code points as utf-8
sequences, and capture slots two per group.

Source: [`src/compile.mach`](../../src/compile.mach)

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `compile` | `fun` | [`regex.compile.compiler.compile`](compile/compiler.md#compile) | compile an Ast to a program |
| `MAX_INSTS` | `val` | [`regex.compile.compiler.MAX_INSTS`](compile/compiler.md#constants) | the most instructions a program may hold |
| `reverse` | `fun` | [`regex.compile.compiler.reverse`](compile/compiler.md#reverse) | compile an Ast to a program that reads the text right to left |
| `Assert` | `tag` | [`regex.compile.program.Assert`](compile/program.md#assert) | an empty-width assertion |
| `Fingerprint` | `rec` | [`regex.compile.program.Fingerprint`](compile/program.md#fingerprint) | what a search scans for to skip: bytes at up to three consecutive offsets, each fitting one of eight buckets, looked up by nibble |
| `Inst` | `tag` | [`regex.compile.program.Inst`](compile/program.md#inst) | one instruction |
| `Look` | `rec` | [`regex.compile.program.Look`](compile/program.md#look) | test an empty-width assertion |
| `Needle` | `rec` | [`regex.compile.program.Needle`](compile/program.md#needle) | bytes some match begins with, a set of bytes at each offset |
| `Prog` | `rec` | [`regex.compile.program.Prog`](compile/program.md#prog) | a compiled program |
| `Save` | `rec` | [`regex.compile.program.Save`](compile/program.md#save) | record the position in a capture slot |
| `Skip` | `tag` | [`regex.compile.program.Skip`](compile/program.md#skip) | how a search skips ahead while no thread is alive |
| `Sparse` | `rec` | [`regex.compile.program.Sparse`](compile/program.md#sparse) | a run of the program's transitions, sorted and disjoint |
| `Split` | `rec` | [`regex.compile.program.Split`](compile/program.md#split) | two ways on, the first preferred |
| `Trans` | `rec` | [`regex.compile.program.Trans`](compile/program.md#trans) | a byte range and where a byte in it leads |
| `dnit` | `fun` | [`regex.compile.program.dnit`](compile/program.md#dnit) | release everything a program holds |
| `size` | `fun` | [`regex.compile.program.size`](compile/program.md#size) | the number of instructions |
| `Seq` | `rec` | [`regex.compile.utf8.Seq`](compile/utf8.md#seq) | a sequence of byte ranges, one per encoded byte |
| `encode` | `fun` | [`regex.compile.utf8.encode`](compile/utf8.md#encode) | encode a code point into out, which holds 4 bytes, giving its length |
| `sequences` | `fun` | [`regex.compile.utf8.sequences`](compile/utf8.md#sequences) | append the sequences of a code point range, in order |

