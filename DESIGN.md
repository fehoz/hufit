# hufit design notes

These design notes explain why hufit keeps its stash audit report sorted, small and free of runtime dependencies.

Scope: stash audit for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Branch names can contain slashes, which look like paths, so the parser treats that case explicitly.
