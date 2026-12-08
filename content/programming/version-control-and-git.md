---
title: Version Control and Git
date: 2026-12-07
---
# Version Control and Git

Version control records changes to files over time. It allows developers to review history, compare versions, collaborate, and recover earlier work. Git is a widely used distributed version-control system.

## Repositories and commits

A Git repository stores project files and their history. A commit is a recorded snapshot with a message describing the change. Good commit messages explain the purpose of a change.

A typical workflow is:

```bash
git status
git add README.md
git commit -m "Document project setup"
git push
```

The staging area lets a developer choose which changes belong in the next commit. Reviewing `git diff` before committing helps catch accidental edits.

## Branches and collaboration

A branch is a movable pointer to a line of development. Developers can work on separate features without immediately changing the main branch. When work is ready, it can be merged after review and testing.

Remote repositories, such as those hosted on GitHub, allow collaborators to share commits. Pull requests provide a place to discuss proposed changes, inspect differences, and run automated checks.

## Resolving conflicts

A merge conflict occurs when Git cannot automatically combine changes. The developer must inspect the affected files, choose the correct combined content, test the result, and complete the merge.

## Security and good practice

Never commit passwords, private keys, access tokens, or other secrets. If a secret is committed, deleting it in a later commit does not erase it from history; revoke or rotate it and follow the provider's remediation process.

## Related topics

- [[python-fundamentals]] introduces a language that can be tracked with Git.
- [[secure-coding-principles]] discusses protecting source code and secrets.
- [[systematic-troubleshooting]] applies version history to debugging.

## Further reading

[Pro Git book](https://git-scm.com/book/en/v2) and [GitHub documentation](https://docs.github.com/en).
