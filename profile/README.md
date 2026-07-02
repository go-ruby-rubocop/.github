<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-rubocop/brand/main/social/go-ruby-rubocop.png" alt="go-ruby-rubocop" width="640"></p>

<h1 align="center">go-ruby-rubocop</h1>
<p align="center"><strong>Ruby's RuboCop linter core in pure Go — cops, offenses &amp; .rubocop.yml, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-rubocop.github.io">Website</a> ·
  📚 <a href="https://go-ruby-rubocop.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-rubocop.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-rubocop/rubocop/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-rubocop is a pure-Go (no cgo) reimplementation of the core of Ruby's **RuboCop** linter — the offense/cop framework, a faithful core cop set, the `.rubocop.yml` configuration model and the default formatters — built on the [go-ruby-parser](https://github.com/go-ruby-parser/parser) Ruby AST and lexer. It inspects a Ruby **source string** (its lines, its token stream and its AST) and emits offenses whose cop name, location and message **byte-match** those the `rubocop` gem produces, **without any Ruby runtime**. The framework is a `Cop` interface (`Inspect(*Source, CopConfig) []Offense`), an `Offense{CopName, Location, Message, Severity, Correctable, Correction}` model, a `Registry` and a `Runner` (the commissioner); the core cop set is 22 cops across Layout / Style / Lint / Metrics. It is the RuboCop backend for [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby), bound by `rbgo` as a native module just like go-ruby-regexp and go-ruby-erb — differential-tested against the gem, 100% coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**rubocop**](https://github.com/go-ruby-rubocop/rubocop) | the library: Ruby's RuboCop linter core in pure Go |
| [**docs**](https://github.com/go-ruby-rubocop/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-rubocop.github.io/docs/) |
| [**go-ruby-rubocop.github.io**](https://github.com/go-ruby-rubocop/go-ruby-rubocop.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-rubocop/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **AST-based, no interpreter.** Detecting an offense from a source string — its
  cop name, its line/column, its message — is deterministic and needs no Ruby
  runtime, so it lives here as pure Go over the go-ruby-parser AST and lexer.
- **Gem byte-exact.** Cop name, location and message text match the `rubocop`
  gem exactly, validated by a differential oracle against the gem.
- **Standalone & reusable.** No dependency on the Ruby runtime; `rbgo` binds this
  module, the same pattern as go-ruby-regexp and go-ruby-erb.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — a faithful core.** The offense/cop framework (`Cop` interface,
`Offense` model, `Registry`, `Runner`/commissioner), a **core cop set of 22 cops**
across **Layout / Style / Lint / Metrics**, the **`.rubocop.yml`** config model
(`ParseConfig` via go-ruby-yaml) and the default formatters
(`SimpleTextFormatter`, `ProgressFormatter` with the byte-faithful summary line).
Each cop computes a source-range `Correction`; the host applies the edit. Validated
by a **differential oracle** against the `rubocop` gem — cop name, location and
message compared byte-for-byte — at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x) and three operating systems. It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
