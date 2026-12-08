[regex](../README.md) / **syntax**

# regex.syntax

the syntax of RE2 regular expressions: parsing a pattern into an Ast

the Ast is the contract between the parser and the compiler. it keeps unicode
class names symbolic, so resolving them against the unicode tables is the
compiler's work.

The directory's root module is [`regex.syntax`](../syntax.md).

| Module | |
| :--- | :--- |
| [`errors`](errors.md) | why a pattern is not a regular expression |
| [`parse`](parse.md) | parse RE2 syntax into an Ast |
| [`tree`](tree.md) | the abstract syntax of a parsed pattern |

