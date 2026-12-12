# regex

Version 0.2.1.

| Artifact | Kind | Entry |
| :--- | :--- | :--- |
| `regex` | `static` | [`regex.lib.regex`](lib/regex.md) |
| `rebar` | `bin` | [`regex.bin.rebar`](bin/rebar.md) |

| Directory | |
| :--- | :--- |
| [`bin/`](bin/README.md) |  |
| [`compile/`](compile/README.md) | compiling a parsed pattern to the byte program every engine runs |
| [`exec/`](exec/README.md) |  |
| [`lib/`](lib/README.md) |  |
| [`syntax/`](syntax/README.md) | the syntax of RE2 regular expressions: parsing a pattern into an Ast |
| [`unicode/`](unicode/README.md) | unicode general categories, scripts and simple case folding, generated from the ucd |

| Module | |
| :--- | :--- |
| [`api`](api.md) | compile a pattern once and search texts with it |
| [`compile`](compile.md) | compiling a parsed pattern to the byte program every engine runs |
| [`syntax`](syntax.md) | the syntax of RE2 regular expressions: parsing a pattern into an Ast |
| [`unicode`](unicode.md) | unicode general categories, scripts and simple case folding, generated from the ucd |

Depends on `std`.
