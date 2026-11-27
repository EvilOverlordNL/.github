# Contributing

- Branch from `main`; every change reaches `main` through a pull request
  (the brain's captured notes are the one exception, see its `CLAUDE.md`).
- One PR = one concern.
- The repository's own checks pass locally (`npm test`, `make review-checks`
  or what its `CLAUDE.md` names).
- A change on a tier A path (listed in that repository's `CLAUDE.md`) is
  security-relevant: tick the box in the PR template; it gets the tier A
  review.
- How each repository merges, and the review loop every session follows:
  `EvilOverlordNL/workflow` (private; `CLAUDE.md` there) and the
  repository's own `CLAUDE.md`.
