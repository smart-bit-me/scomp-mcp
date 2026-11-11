# Component implementation steps

Reviewed 2026-11-11. Shared priorities and cross-component decisions are
maintained in the private project plans; this checklist owns local work only.

- [ ] Verify the current release with intended MCP hosts; record host versions
  and structured-content compatibility.
- [ ] Add bounded reconnect-outcome diagnostics without credentials or terminal
  content; verify retryable and terminal failures.
- [ ] Verify published release downloads/checksums/provenance and the Homebrew
  upgrade path after each release.

October dogfood findings and completed optimizations remain in
`docs/mcp-review-2026-10-29.md`; the local integration workflow is in
`docs/local-e2e.md`. Structured execution is a separate future protocol decision.
