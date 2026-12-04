## Summary

<!-- What does this PR change, and why? Keep it to a few sentences. -->

## Linked issue

<!-- Use "Fixes #123" if this fully resolves the issue, or "Refs #123" if not. Link related PRs in other repos (frontend / backend / iac) too. -->

## Type of change

- [ ] Bug fix
- [ ] New feature
- [ ] Refactor / cleanup (no behavior change)
- [ ] Documentation
- [ ] Dependencies / build / CI
- [ ] Breaking change (API shape, data layout, config/env var, Terraform resource names)

## How was this tested?

<!-- Commands you ran (lint, tests, build, terraform validate) and manual steps. If something could not be run (e.g. needs AWS), say so. -->

## Screenshots / recording (UI changes)

<!-- Before / after. Do not include real user data. -->

## Cross-repo and deployment notes

<!-- Does this need a matching change in another repo? Which should deploy first? Any migration steps, new env vars, parameters, or `terraform init -upgrade`? Write "None" if not applicable. -->

## Checklist

- [ ] This PR targets the right branch: `dev` (frontend, backend) or `main` (iac)
- [ ] The change is focused: no unrelated cleanup or reformatting
- [ ] I ran the relevant lint / tests / build, and they pass
- [ ] I added or updated tests where behavior changed
- [ ] I updated documentation where needed
- [ ] No secrets, credentials, env files, `*.tfvars`, `var/*.yml`, or real user data are included
- [ ] The code does not hard-code a specific organization, domain, or internal URL
- [ ] I understand every change in this PR and can explain it during review
