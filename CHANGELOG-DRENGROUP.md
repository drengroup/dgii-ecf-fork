# Dren Group Fork Changelog

This fork lives at `drengroup/dgii-ecf-fork`. Tracks upstream `victors1681/dgii-ecf` (MIT-licensed) and adds security/dependency hardening for production use in the **dren-core dgii-engine** consumed by Cuadrato + contabilidad1.

## 2026-06-21 — chore/audit-fix-2026-06-21 (forked from upstream v1.8.0 @ 7ce51dc)

Production dependencies hardened to **0 advisories** while preserving full API compatibility with upstream.

Changes:
- `axios` ^1.7.9 → `^1.12.0`     — closes GHSA-898c-q2cr-xwhg (DoS + Header Injection via Prototype Pollution)
- `form-data` ^4.0.0 → `^4.0.4`  — closes GHSA-hmw2-7cc7-3qxx (CRLF injection)
- `follow-redirects` (transitive) — pulled in via axios 1.12 (closes GHSA-r4q5-vmmm-2653)
- `@xmldom/xmldom` pinned `^0.8.10` (latest 0.8.x; 0.9.x has breaking API changes in `Document` typing)

Verified:
- `npm audit --omit=dev` → **0 vulnerabilities**
- `npm run build` → clean Babel transpile of 44 files
- Runtime smoke test (load library, type-check `ECF`, `P12Reader`, `Signature`) → all functions present

Dev-dep vulnerabilities (jest 29.x transitive — 24 issues) intentionally NOT upgraded; jest 30.x is a breaking change and these advisories don't affect runtime.

## Upstream tracking

- Last upstream merge: PR #23 `chore/bump-version-1.8.0` (2026, commit `7ce51dc`)
- Rebase cadence: monthly, or on-demand when upstream releases a security patch.
