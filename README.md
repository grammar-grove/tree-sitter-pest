# tree-sitter-pest

[![CI](https://github.com/grammar-grove/tree-sitter-pest/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-pest/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Pest, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Imported with its history from [pest-parser/tree-sitter-pest](https://github.com/pest-parser/tree-sitter-pest). Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Limitations

- Only `ANY`, `DROP`, `EOI`, `NEWLINE`, `PEEK`, `PEEK_ALL`, `POP`, `POP_ALL` and `SOI` are `builtin` nodes; the `ASCII_*`
  and Unicode property rules parse as `const`, like a rule of your own.
- The parser is more lenient than pest: it does not reject a rule that redefines a built-in name or an identifier that
  starts with `PUSH`.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
