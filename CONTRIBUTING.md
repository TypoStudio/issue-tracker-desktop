# Contributing

Thanks for your interest in contributing.

## Where things live

This repository holds the released builds of the Simple Issue Tracker desktop app (installers and update files, on the Releases page), the README, the install guides and the screenshots.
**The source code is not here.** It lives in
[TypoStudio/issue-tracker](https://github.com/TypoStudio/issue-tracker), under `app/`.

| You want to | Go to |
|---|---|
| Report a bug or ask for a feature | [Issues of TypoStudio/issue-tracker](https://github.com/TypoStudio/issue-tracker/issues) |
| Change the code | A pull request to `develop` of [TypoStudio/issue-tracker](https://github.com/TypoStudio/issue-tracker), following its [CONTRIBUTING.md](https://github.com/TypoStudio/issue-tracker/blob/main/CONTRIBUTING.md) |
| Fix or improve what is in this repository (the README, the install guides, screenshots) | A pull request here, as described below |

Release files (the assets on the Releases page) are built and signed by the maintainers and are
not changed through pull requests.

## Branches

The branch rules are the same as in the main repository.

| Branch | Purpose |
|--------|---------|
| `develop` | Integration branch. **Every pull request targets `develop`.** |
| `main` | Releases only. Maintainers bring `develop` over when they publish a release, so `main` always describes the latest released version. |
| `docs/<slug>`, `fix/<slug>` | Topic branches, cut from `develop`. Use a short kebab-case slug, e.g. `docs/install-guide-typo`. |

Pull requests opened against `main` are retargeted to `develop` or closed.

## Workflow

1. **Fork** the repository and create a topic branch from `develop`:

   ```bash
   git remote add upstream https://github.com/TypoStudio/issue-tracker-desktop.git   # once
   git fetch upstream develop
   git switch -c docs/<slug> upstream/develop
   ```

   A fork made with GitHub's default "copy the `main` branch only" option has no
   `develop`, which is why the branch starts from `upstream`.

2. **Commit** with a clear, present-tense message (`docs: fix the download link for Windows`).
3. **Open a pull request** against `develop` and fill out the template. One topic per pull request.

By participating in this project you agree to abide by the
[Code of Conduct](https://github.com/TypoStudio/issue-tracker/blob/main/CODE_OF_CONDUCT.md).

## Reporting security issues

Please **do not** open public issues for security vulnerabilities. Use *Security → Report a
vulnerability* (private security advisory) on
[TypoStudio/issue-tracker](https://github.com/TypoStudio/issue-tracker/security) instead.

## License

By contributing, you agree that your contributions will be licensed under the
[Functional Source License, Version 1.1, ALv2 Future License](./LICENSE) (FSL-1.1-ALv2).
