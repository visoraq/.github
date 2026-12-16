## Summary

<!-- Briefly describe what this PR changes and why. -->

## Type of Change

- [ ] Bug fix (non-breaking)
- [ ] Feature (non-breaking)
- [ ] Breaking change
- [ ] Refactor / Chore / CI / Docs

## Verification Checklist

- [ ] `npm run typecheck` and `npm test` pass locally
- [ ] No private keys, tokens, `.env` files, or developer absolute paths committed
- [ ] **Platform / Pipeline:** MongoDB-only (no SQL / SQLite dependencies introduced)
- [ ] **SDK (`visoraq-sdk`):** `npm run compliance:check` passes (8/8) and original Potree `LICENSE` is untouched
- [ ] No unintended `npm publish` or public release tag created
