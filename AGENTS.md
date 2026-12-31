# Repository instructions

- Keep code and comments in English. Preserve the existing WooCommerce payment and checkout contracts.
- Treat payment, authentication, webhooks and order state as security-sensitive; use deterministic regression tests for material changes.
- Never expose credentials, customer/payment data or private vulnerability details in repository content or logs.
- Keep the separately maintained SDK submodule pinned; do not modify upstream repositories without explicit authorization.
- Review existing issues, branches and PRs before changes. Verify relevant checks, preserve compatibility and update documentation and changelog where affected.
- Follow SECURITY.md for private reporting.
