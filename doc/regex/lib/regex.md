[regex](../README.md) / [lib](README.md) / **regex**

# regex.lib.regex

regular expressions with RE2 syntax, matched in linear time

the public surface of mach-regex, so consumers write `use regex.lib.regex;`
and reach everything through it. the syntax tree, the compiler and the
unicode tables stay reachable by their full paths, regex.syntax,
regex.compile and regex.unicode, for tools that need them.

Source: [`src/lib/regex.mach`](../../../src/lib/regex.mach)

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `Cache` | `rec` | [`regex.api.Cache`](../api.md#cache) | the scratch of searching with one Regex |
| `Iter` | `rec` | [`regex.api.Iter`](../api.md#iter) | where a search for successive matches has reached |
| `Match` | `rec` | [`regex.api.Match`](../api.md#match) | a match's bounds |
| `NONE` | `val` | [`regex.api.NONE`](../api.md#constants) | a capture slot for a group that took no part in the match |
| `Options` | `rec` | [`regex.api.Options`](../api.md#options) | how a pattern is compiled |
| `Regex` | `rec` | [`regex.api.Regex`](../api.md#regex) | a compiled pattern |
| `cache` | `fun` | [`regex.api.cache`](../api.md#cache-1) | make the scratch for searching with a Regex |
| `cache_dnit` | `fun` | [`regex.api.cache_dnit`](../api.md#cache_dnit) | release a Cache |
| `captures` | `fun` | [`regex.api.captures`](../api.md#captures) | the leftmost match at or after an offset, with every group's bounds |
| `compile` | `fun` | [`regex.api.compile`](../api.md#compile) | compile a pattern with the default options |
| `compile_with` | `fun` | [`regex.api.compile_with`](../api.md#compile_with) | compile a pattern with options |
| `dnit` | `fun` | [`regex.api.dnit`](../api.md#dnit) | release a Regex |
| `error_text` | `fun` | [`regex.api.error_text`](../api.md#error_text) | the message for a compile error |
| `find` | `fun` | [`regex.api.find`](../api.md#find) | the leftmost match at or after an offset |
| `group_count` | `fun` | [`regex.api.group_count`](../api.md#group_count) | the number of capturing groups, not counting the whole match |
| `group_index` | `fun` | [`regex.api.group_index`](../api.md#group_index) | the index of a named group |
| `group_name` | `fun` | [`regex.api.group_name`](../api.md#group_name) | a group's name |
| `is_match` | `fun` | [`regex.api.is_match`](../api.md#is_match) | whether the Regex matches anywhere in a text |
| `iter` | `fun` | [`regex.api.iter`](../api.md#iter-1) | a search for successive matches from the start of a text |
| `next` | `fun` | [`regex.api.next`](../api.md#next) | the next match of a successive search, as Go's FindAll gives them |
| `Plan` | `rec` | [`regex.api.Plan`](../api.md#plan) | how searches with a Regex run, for a debug dump |
| `plan` | `fun` | [`regex.api.plan`](../api.md#plan-1) | how searches with a Regex run |
| `quote` | `fun` | [`regex.api.quote`](../api.md#quote) | append a text with every metacharacter escaped, so it compiles to a pattern that matches exactly that text |
| `reach` | `fun` | [`regex.api.reach`](../api.md#reach) | where a search first knows there is a match at or after an offset |
| `slot_count` | `fun` | [`regex.api.slot_count`](../api.md#slot_count) | the capture slots a captures call fills, two per group and two for the match |
| `Error` | `rec` | [`regex.syntax.errors.Error`](../syntax/errors.md#error) | a syntax error |
| `Kind` | `tag` | [`regex.syntax.errors.Kind`](../syntax/errors.md#kind) | the kind of a syntax error |

