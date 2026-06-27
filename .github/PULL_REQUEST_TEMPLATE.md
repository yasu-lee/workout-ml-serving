# Pull Request

## Summary
<!-- What changed and why, in 2–4 lines. Reviewer should be able to grasp intent without opening the diff. -->



## Type
<!-- Tick exactly one. Matches the Conventional Commit prefix in the PR title. -->
- [ ] `feat`     — new feature
- [ ] `fix`      — bug fix
- [ ] `refactor` — code change that neither fixes a bug nor adds a feature
- [ ] `perf`     — performance-only change
- [ ] `test`     — adds or fixes tests
- [ ] `docs`     — documentation only
- [ ] `build`    — build system / dependencies
- [ ] `ci`       — CI configuration
- [ ] `chore`    — other maintenance

## Linked items
<!-- Reference issues, ADRs, runbook entries, and requirement IDs from docs/traceability.md -->

- Closes #
- Requirement ID(s):
- ADR:

## Testing
<!-- What was tested and how. -->

- [ ] Unit tests added / updated
- [ ] Integration tests added / updated
- [ ] Coverage maintained or improved (CI gate must pass)
- [ ] Manual verification performed (steps below)

<details>
<summary>Manual verification steps</summary>

```
(commands / curl / screenshots)
```
</details>

## Traceability
<!-- One row per requirement touched. Add rows as needed. Pull REQ-IDs and TEST-IDs from docs/traceability.md. -->

| Requirement ID | Test ID(s) | Result |
| -------------- | ---------- | ------ |
| REQ-           | TEST-      | ✅ / ❌ |

## Risk / blast radius
<!-- Bound the change. Anything irreversible? Schema migration? Public API change? -->

- [ ] DB migration included and reversible
- [ ] Public API surface unchanged (or versioned + documented)
- [ ] Backwards compatible at the wire level
- [ ] No new external dependencies (or justified below)

## Reviewer checklist
- [ ] No secrets / credentials in diff
- [ ] OpenAPI / docs regenerated if API changed
- [ ] Observability: new code paths emit logs / metrics / traces where appropriate
- [ ] Model artifacts: evaluation gate passes (MAE / accuracy threshold)
- [ ] Runbook updated if operational behavior changed
