# Contributing to ATP Open Source Projects

Thank you for your interest in contributing! All ATP open source repositories accept
contributions via the standard GitHub **fork → pull request** model. You do not need
to be an ATP employee or have a corporate account — a regular GitHub account is all
you need.

## Prerequisites

- A [GitHub account](https://github.com/join)
- Git installed locally
- Familiarity with the project you wish to contribute to

## Workflow

### 1. Fork the repository

Click **Fork** in the top-right corner of the repository page on GitHub. This creates
a personal copy of the repository under your own GitHub account.

### 2. Clone your fork

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 3. Create a feature branch

Always work on a dedicated branch — never commit directly to `main`.

```bash
git checkout -b feature/short-description
```

Use a descriptive branch name, e.g. `fix/null-pointer-in-parser` or
`feat/add-retry-logic`.

### 4. Make your changes

- Follow the coding conventions described in the project's `README.md`
- Keep changes focused — one concern per pull request
- Add or update tests where applicable
- Ensure your changes do not break existing tests

### 5. Commit and push

```bash
git add .
git commit -m "feat: short description of what and why"
git push origin feature/short-description
```

We follow [Conventional Commits](https://www.conventionalcommits.org/) — please use
prefixes such as `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`.

### 6. Open a pull request

Go to the **original ATP repository** on GitHub. GitHub will typically show a banner
prompting you to open a pull request from your recently pushed branch. Click
**Compare & pull request**.

Fill in the pull request template:
- A clear title following Conventional Commits
- A description of *what* changed and *why*
- Reference any relevant issues (`Closes #123`)

### 7. Respond to review feedback

A maintainer will review your pull request. You may be asked to make changes. Push
additional commits to your branch — the pull request updates automatically. Do not
force-push after a review has started, as it discards review history.

### 8. Merge

Once all required checks pass and the required maintainer approval is received, an
ATP maintainer will merge your pull request. You do not need to do anything further.

## Contributor Licence Agreement (CLA)

Before your first pull request can be merged you will be asked to sign our
Contributor Licence Agreement. The CLA assistant bot will comment on your pull
request with instructions. Signing is a one-time step per GitHub account.

## Code of Conduct

All contributors are expected to follow our [Code of Conduct](./CODE_OF_CONDUCT.md).

