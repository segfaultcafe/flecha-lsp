# Changelog

## 0.2.0 - 2026-11-30

- Add `flecha-lsp --version`, reporting the standalone server package version
  without starting the analyzer or entering the LSP transport loop.
- Add support for Flecha 0.4.0 and consume the self-hosted
  `flecha/json` 0.2 compatibility line.

## 0.1.2 - 2026-11-14

- Route diagnostics only to their matching document instead of interpreting
  dependency-file byte offsets against the active editor buffer.
- Preserve and test analyzer diagnostic source paths through publication.

## 0.1.1 - 2026-11-14

- Suppress analyzer diagnostics whose snapshot version no longer matches the
  editor document, preventing transient results from replacing current state.
- Cover superseded and current snapshots in the end-to-end LSP lifecycle test.

## 0.1.0 - 2026-11-09

- Implement JSON-RPC 2.0 and LSP `Content-Length` framing over standard IO.
- Synchronize full documents through `didOpen`, `didChange`, and `didClose`.
- Bridge editor buffers to `flecha analyze --stdio` and publish syntax and
  semantic diagnostics using UTF-16 LSP positions.
- Discover an optional Longbow package graph for dependency-aware analysis.
- Provide versioned Linux, macOS, and Windows release archives.
