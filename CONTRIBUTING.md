# Contributing to AeroGuard

## Branch and review workflow

1. Start from the latest `main` and create a short, descriptive branch, such as `docs/api-contract`. Use `feature/` for new development work, `fix/` for fixes, and `hotfix/` for urgent verified fixes in the relevant repository.
2. Keep each change focused. Reference the related issue or decision record when one exists. Mark proposed decisions as drafts and preserve existing approved records and their titles.
3. Open a pull request into `main`. Explain the change, list any affected contracts or repositories, and include the checks you ran.
4. Have someone other than the author review the change. Resolve review feedback and complete the relevant checks. Obtain approval from Abi, the Team Leader, before merging.
5. Use the pull request to merge routine changes. The team follows this review policy on GitHub Free.

## Checks before requesting review

- Check links, paths, and rendering of changed Markdown.
- Check affected contracts against related repositories or link the coordination task.
- Use synthetic data for examples and approved, sanitized evidence for verification.
- Check staged files for credentials, private PHI records, field images, and unapproved or confidential material. A private repository still requires approval to store sensitive information.
