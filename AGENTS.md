# Dependency upgrades

Before recommending automerge for a dependency upgrade, inspect this repository's use of the dependency and run `pnpm test` on the current PR head. Require `Endor dependency contract` to complete with `SUCCESS` for that same head; missing, skipped, pending, or failed checks do not pass.

Preserve existing test assertions and the upgrade's security fixes. Do not delete or skip tests, revert the upgrade, or disable a security guard to make CI green.

Application code may be repaired to preserve existing behavior while retaining the security fix. Keep applicable safety guards bounded and verify they still reject inputs beyond their limits. If compatibility or retained protection cannot be proven, hold the PR for human review.

## Source comments

- Omit explanatory source comments by default. Use clear names, types and focused tests instead of prose.
- Do not add PR-history notes (`#12345`, "removed old code"), test step narration, regex restatements, or fake/detached `// SAFETY:` labels.
- Never add `@ts-ignore` or `@ts-nocheck` (use `@ts-expect-error` only for negative type tests). Lint disables must name explicit rule(s); never add blanket disables.
- Preserve legal notices, shebangs, consumer-verified machine directives, type tags and public API contract docs. External OS, vendor or protocol constraints that cannot be encoded in code or tests require reviewer verification — do not invent comment tag bypasses.
