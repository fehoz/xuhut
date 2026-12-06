# xuhut design notes

These design notes explain why xuhut keeps its redirect score report sorted, small and free of runtime dependencies.

Goals: redirect score for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A 304 response carries no body, so validators matter, so the parser treats that case explicitly.
