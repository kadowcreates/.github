# Contributing

Trunk-based: `main` is always releasable, and work lands on it through short-lived branches.

1. Branch from `main`; keep the branch to a day or two.
2. Open a pull request. CI must pass.
3. Title the pull request as a [Conventional Commit](https://www.conventionalcommits.org/)
   (`fix: ...`, `feat: ...`, `feat!: ...` for a breaking change). It is squash-merged, so the
   title becomes the commit, and release tooling reads it to pick the next version.
4. Never edit a version number by hand where the repository releases with release-please.

Unfinished work hides behind a flag or stays on its branch; it never breaks `main`.
