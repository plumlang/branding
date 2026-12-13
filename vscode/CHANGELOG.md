# Changelog

## Unreleased

- Raw strings `r"..."` and `r"""..."""` ([plumlang/plumlang#197](https://github.com/plumlang/plumlang/issues/197)):
  no escapes and no interpolation, scoped `string.quoted.raw.*` with the `r` as `storage.type.string`.
- A width or precision from an expression in a format, `{name:<{width}}`, `{ratio:>{w}.{p}f}`
  ([plumlang/plumlang#193](https://github.com/plumlang/plumlang/issues/193)): the nested `{...}` is highlighted as
  code, the format text around it as `constant.other.format-spec`.
- One-line `match` arms separated by commas ([plumlang/plumlang#192](https://github.com/plumlang/plumlang/issues/192))
  need nothing new: the commas are punctuation, as before.
- Ranges with a step, `99..=0 step -1` ([plumlang/plumlang#194](https://github.com/plumlang/plumlang/issues/194)):
  `step` is `keyword.control.loop.plum` after a range and an ordinary name elsewhere (`plant step = 2`).
- `throw` used as a value, `x ?? throw E()` ([plumlang/plumlang#190](https://github.com/plumlang/plumlang/issues/190)),
  needs nothing new: `throw` is a keyword wherever it is.
- Tuples ([plumlang/plumlang#191](https://github.com/plumlang/plumlang/issues/191)): the number of an item,
  `pair.0`, `nested.0.1`, is `constant.numeric.integer` (`.0.1` is never a float), and each name in
  `plant (q, r) = ...` and `root (LOW, HIGH) = ...`, nested brackets and `_` included, is declared like the
  name after `plant` or `root`. Tuple types and values, `(int, str)` and `(1, "a")`, need nothing new.

## 1.0.2

- Block comments `#[ ... ]#`, nested and over several lines, and `##` doc comments
  ([plumlang/plumlang#161](https://github.com/plumlang/plumlang/issues/161)), with their own scopes
  (`comment.block.plum`, `comment.line.documentation.plum`). **Toggle Block Comment** writes `#[ ... ]#`.

## 1.0.1

- Highlighting follows the current language
  ([plumlang/branding#8](https://github.com/plumlang/branding/issues/8)): every keyword (`seed`, `trait`, `kind`,
  `match`, `try`/`catch`/`finally`/`throw`, `spawn`, `weak`, `self`, `super`, `is`, `as`, ...), `good`/`bad` and
  `true`/`false`, and numbers in hex, octal and binary, with `_` separators and exponents. String escapes,
  `{...}` interpolation highlighted as code, formats such as `{price:.2}`, and `"""` strings. Names of trees,
  traits, kinds, functions, constants and built-in types.
- Removed what Plumlang doesn't have: `elif`, `void`, `#[ ... ]#` block comments, `++`, `&&`, `||`.
- Indentation follows brackets; `"` doesn't auto-close inside strings and comments.
- The grammar is tested against Plumlang's shared highlighting sample in CI.

## 1.0.0

- The first stable release of the Plumlang extension.
- Language support through `plum lsp`: errors as you type, hover, go to definition, completion, document symbols
  and formatting. Needs `plum` on your `PATH`
  (`curl -fsSL https://plum.elixpo.com/install.sh | sh`, `irm https://plum.elixpo.com/install.ps1 | iex`, or
  `brew install plumlang/tap/plum`), or set `plum.path`.
- Commands: **Plum: Run File** and **Plum: Restart Language Server**.
- Syntax highlighting for `.plum` files, and the Plumlang file icon.

## 0.2.0

- The language client for `plum lsp`.

## 0.1.x

- Syntax highlighting and the `.plum` file type.
