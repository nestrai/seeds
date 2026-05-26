# Extensibility

## Code is extended more than it is rewritten

The first version handles one case. The second case is what proves whether your design holds. Optimize for the second one without paying for it before it exists.

### Depend on abstractions at boundaries

- Modules that talk to the outside world (I/O, APIs, external processes) communicate through interfaces, not concrete types.
- Internal helpers can stay concrete -- abstraction has a cost, only spend it where the boundary matters.
- Accept interfaces, return structs (Go). Trait at the public edge, struct underneath (Rust). Protocol at the seam (Python).

### Separate concerns

- Business logic does not call I/O directly. I/O does not contain business logic.
- Configuration parsing does not validate semantics. Validation does not parse.
- Presentation does not own the data model. The data model does not know about presentation.
- When you find yourself reading a file, parsing it, validating it, and rendering output in one function: stop. That is four concerns in one place.

### Design for N instances from the start

- If it works with one variant, adding a second should be a config change, not a code change.
- Configuration outlives code. Make the difference between variants live in config files, not in if-else branches.
- This applies to: providers, sinks, sources, transports, formats, environments, target machines.

### Module boundaries for new external dependencies

- New external dependencies live in their own module from the first line of integration. CLI tools, API clients, sinks, transports, file formats: each gets a dedicated file or sub-module.
- Before you write the integration, name the path where a second variant (different CLI, different API, different sink) would live. If you cannot name it without rewriting your current code, your boundary is wrong.
- Modularize files now; abstract via traits only when variant #2 actually exists.

### YAGNI: don't pre-build the second case

- Three similar lines are better than a premature abstraction. The right complexity is the minimum needed for the current task.
- Module boundaries are not abstractions. Putting GitHub-specific code in `notify/github.rs` costs nothing extra. Adding `trait Sink` with three speculative implementors costs everything.
- The rule is: separate the location, defer the abstraction.

### Smell: rewriting to add the second variant

- If adding a second provider, sink, transport, or format requires editing the code path that handles the first one, the boundary was wrong.
- The fix is structural: extract the existing variant into its own module, then add the second alongside it. Do not patch in-place.
- Catch this smell during code review -- not after the second variant has been merged with copy-paste.
