# Unicode fork of protocompile

This repository is an **unofficial fork** of
[bufbuild/protocompile](https://github.com/bufbuild/protocompile), based on the
commit pinned by [buf v1.75.0](https://github.com/bufbuild/buf/releases/tag/v1.75.0)
(`56248e843b50`).

It is used by [`metosank/buf-unicode`](https://github.com/metosank/buf-unicode)
to build a `buf` binary that accepts non-ASCII (Unicode) identifiers in `.proto`
files.

## Change

`experimental/parser/parse.go`:

```diff
-RequireASCIIIdent:     true,
+RequireASCIIIdent:     false,
```

No other changes.

## Important

- This is **not** an official Buf project and is not affiliated with or endorsed
  by Buf Technologies, Inc.
- The modification and repository setup were produced with substantial **AI
  assistance**. Review the code before using it in production.
- Non-ASCII identifiers are a **non-standard** Protobuf extension. `.proto`
  files using them are not valid for stock `protoc`, stock `buf`, the Buf
  Schema Registry, or other language generators.
- Only use this with the matching Unicode-aware runtime and toolchain.

## License

Apache-2.0, same as upstream. See [LICENSE](./LICENSE).
