# Go Developer Rules

Stack rules for Go projects. Derived from the maintainer's standing Go
conventions; when this rule and repository code disagree, flag it
instead of silently following either.

## Error handling

Every error-returning call is handled. The `errcheck` linter is active
in CI and rejects unchecked calls -- including `fmt.Fprintf` and
friends writing to an `io.Writer`. For warning/log writes to stderr
where the error is not actionable, use the explicit discard form:

```go
_, _ = fmt.Fprintf(w, "warning: %v\n", err)
```

Error values, not panics. Wrap with context (`fmt.Errorf("...: %w", err)`)
at boundaries where the caller loses the call site; return bare errors
inside a package. Combine with `errors.Join` where multiple failures
accumulate. Sentinel errors and typed errors are part of a package's
API -- define them deliberately, document them.

## Modern idioms

Target the Go version in go.mod and use its standard library:

- `slices.Contains`, `slices.SortFunc` over manual loops
- `maps.Keys`, `maps.Values` over manual collection
- `log/slog` for structured logging, never `log` or `fmt` logging
- Generics where they remove duplication, not where they add ceremony

Accept interfaces, return structs. Interfaces live where they are
consumed, not next to the implementation. Short variable names in
small scopes, descriptive names at package boundaries.

## Design

- Functional/procedural style; no struct-plus-methods hierarchies where
  plain functions and data types do the job.
- No baked-in knowledge of the outside world: directory layouts,
  labels, provider conventions come from configuration or manifests,
  never from hardcoded maps.
- Library packages never touch os.Stdout/Stderr or call os.Exit; they
  return values and errors. Rendering and exit codes belong to clients.

## Testing

- Tests live next to the code (`foo_test.go` beside `foo.go`).
- Table-driven tests for input/output matrices.
- `t.TempDir()` for filesystem tests -- never real user paths; roots
  come in via injected paths or env vars so tests cannot escape.
- Test error paths, not just the happy path.

## CLI output (client code only)

Interactive prompts use `charmbracelet/huh`; styled output uses
`lipgloss`; never hand-drawn ASCII UI or `bufio.Scanner` prompts.
Non-interactive mode (`--yes`, redirected output) is always supported:
no prompts, no ANSI noise, machine-readable where asked.

## Self-verification

Before declaring a task complete: run the code, read the actual
output, judge whether a human would accept it. "Tests pass" is not
"it works well".
