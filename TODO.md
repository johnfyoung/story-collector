# TODO

- [ ] **Upgrade React Router v6 → v7.** `npm audit` flags a high-severity ReDoS in
  `react-router` (GHSA-x8j4-g9rr-8j87, `matchPath`/`matchRoutes` trailing-slash handling).
  No v6 release is patched; the fix needs `react-router-dom` 7.18.8+, a major upgrade.
  Low urgency: the bug runs client-side, so it can only hang the visitor's own browser tab.
