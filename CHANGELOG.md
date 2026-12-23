# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2026-12-23

### Added

- `Options.lines` has each line of a text searched as a text of its own: `^`, `\A`, `$` and `\z` are the ends of a line, and no match reads a newline. Finding the lines a pattern matches takes one search of the text rather than one of each line (#81).
- `reach` gives where a search first knows there is a match, which with `lines` tells the line without the time `find` takes to work out where its match begins and ends (#81).

### Changed

- A text without a literal every match contains is answered with no match by a scan for the literal, before any engine starts. It was only so for a pattern that cannot span a newline and has no prefix, so `(\w{0,20}\s?){0,5}q` built DFA states for every line of a text with no `q`. Over 60,000 such lines it takes 4.3 ms where it took 2.3 s (#54).
- The literal is found within groups, repeats that must match at least once, across assertions, and among caseless characters under `(?i)`, where only the plain literals of the pattern's top concatenation were looked at. More patterns also skip to the literal's line (#54).

## [0.3.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.2.3] - 2026-12-13

### Changed

- A pattern whose every match begins at a prefilter candidate (a prefix literal, a literal set or a set of first bytes) takes its bounds from the forward DFA anchored at each candidate in turn, instead of finding the start with the backward DFA. The first candidate that matches anchored is the leftmost match. A guard charges failed anchored runs against the text they covered and falls back to the two-pass search past a constant factor, so search time stays linear. LangArena's Template::Regex runs 23% faster (1.78 s to 1.37 s) (#76).

## [0.2.2] - 2026-12-12

### Added

- `regex.api` forwards the compile error types `Error` and `Kind`, so a caller names `res[api.Regex, api.Error]` with only `regex.api` imported (#69).
- `api.plan(re)` returns a `Plan` record naming the passes a pattern takes: its bounds, groups, skip and scan (#70, #72).

### Changed

- Captures come from the DFA's match bounds where the pattern fixes every group's distance from them, so the backtracking pass is skipped, and fixed-length patterns skip the backward DFA. LangArena's Template::Regex goes from 4.7x to about 1.5x C (#70).
- A search skips ahead on a prefix literal, a literal set, first bytes or an inner literal, with AVX2 or SSSE3 chosen at run time and NEON on aarch64. Case folding is included. LangArena's Etc::LogParser runs about 3.5x faster, ahead of C. The std range is `^10.11.0` (#72).

### Fixed

- A vector scan that ran out of whole blocks read one byte past the end of the text, which could fault at a page boundary (#72).

## [0.2.1] - 2026-12-11

### Changed

- The compiler range is `^8` and std `^10.9.0`, the demos' too, and dependencies are pinned in `mach.toml`, with `dep/` no longer tracked (mach#5311).

## [0.2.0] - 2026-09-27

Searching is several times to thousands of times faster. On rebar's curated suite mach-regex goes from 54 times the fastest engine (geometric mean) to 5.1, ahead of Go's regexp at 14.7 and near RE2 at 4.1.

### Added
- A lazy DFA in front of the Pike VM (#33). `is_match` runs it forward and stops at the first match. `find` runs it forward to where the leftmost match ends, then over a reverse program (#32) back to where it begins. Its states live in an arena in the `Cache` sized when the cache is made, so a search still allocates nothing, and a search that thrashes the arena falls back to the Pike VM. Transitions are indexed by byte class (#31), tagged so the search tests one word per byte (#43), and walked by a tight inner loop (#49).
- A one-pass engine (#35) and a bounded backtracker (#36) resolve the groups of a match whose bounds the DFA has found, within that span (#50), with the Pike VM for what neither takes.
- Prefilters that skip ahead while no match is in progress (#34, #56). A required literal prefix is found by its rarest byte. A pattern whose matches begin with one of up to sixteen uncommon bytes, as an alternation of names does, scans for any of them. A pattern that cannot span a newline and must contain a literal skips to the line of the literal's next occurrence, as grep does (#54).
- A `rebar` bin artifact, a runner for benchmarking against other engines with rebar (#29).

### Changed
- Compiling takes about 1.3 to 2 times as long as in 0.1.0, the cost of building the reverse program and the one-pass table, which #45 cut back from twice that. Making a `Cache` reserves the DFA arena, sized from the pattern and at most 2 MiB per direction.
- Tests live inline in the modules they test, and a plain `mach test .` runs them all (#27).
- The documentation is split out of the README (#25): guides to usage, syntax and matching in `doc/guide/`, the API reference generated by `mach doc` in `doc/` and checked in CI, one project per example under `demo/`, and `CONTRIBUTING.md`.

## [0.1.0] - 2026-09-26

The first release: regular expressions with RE2's syntax and semantics, matched in time linear in the pattern and the text, in pure Mach on std alone.

### Added
- The full RE2 syntax (#2): literals and UTF-8 text, `.`, bracket classes with ranges, negation, POSIX classes and Perl and Unicode members, Perl classes `\d \s \w` and their negations, Unicode classes `\pL`, `\p{Greek}`, `\PL` and `\p{^Greek}`, escapes including octal, `\x{10FFFF}` and `\Q...\E`, the anchors `^ $ \A \z` and ASCII word boundaries `\b \B`, the flags `i m s U` in groups and as `(?flags:...)`, capturing, named and non-capturing groups, greedy and lazy repetition with bounds up to 1000, and alternation. Every error is located at its byte offset.
- Unicode 18.0.0 general categories, scripts and simple case folding, generated from the UCD by `tools/unicode-tables` and checked in CI against a fresh run (#3, #12).
- A compiler to a byte program whose classes are UTF-8 automata with sparse transitions and shared tails, so every code point takes 11 instructions and `\pL` 313 (#4).
- A Pike VM search with captures, leftmost-first by default and leftmost-longest as an option, starting only at code point boundaries, with all scratch in a caller-owned `Cache` so a search makes no allocation (#5).
- The public API through `use regex;`: `compile`, `compile_with` and `Options`, `cache`, `is_match`, `find`, `captures`, `iter` and `next` with Go's FindAll iteration, `group_count`, `group_name`, `group_index`, `error_text` and `quote` (#5).
- RE2's `re2-search.txt` as the conformance suite: all 7232 checks pass in full and partial match under leftmost-first and leftmost-longest (#6).
- A search for a pattern with a required literal prefix scans for it sixteen bytes at a time (#7).
- The README with the syntax reference, the API and examples that compile (#8).
