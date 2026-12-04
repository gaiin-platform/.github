# Contributing to Amplify GenAI

Thanks for helping improve Amplify! This guide applies to all Amplify repositories in the `gaiin-platform` organization unless a repository says otherwise.

| Repository | What it is |
|---|---|
| [`amplify-genai-frontend`](https://github.com/gaiin-platform/amplify-genai-frontend) | Web UI (Next.js / React / TypeScript) |
| [`amplify-genai-backend`](https://github.com/gaiin-platform/amplify-genai-backend) | APIs, models, integrations, Lambda services (Serverless, Python and Node) |
| [`amplify-genai-iac`](https://github.com/gaiin-platform/amplify-genai-iac) | Terraform for AWS infrastructure and deployment |

Please also read our [Code of Conduct](CODE_OF_CONDUCT.md).

## Where things go

- **Questions, ideas, and show-and-tell:** [org Discussions](https://github.com/orgs/gaiin-platform/discussions). Start with the [guide to where to post what](https://github.com/orgs/gaiin-platform/discussions/41).
- **Bugs and concrete, actionable requests:** Issues in the repository the problem lives in.
- **Security vulnerabilities:** do **not** open a public issue or PR. See [SECURITY.md](SECURITY.md).

## Before you start

1. **Search first.** Check open and closed issues, open pull requests, and Discussions for the same problem or idea.
2. **Open or comment on an issue for anything non-trivial** (new features, behavior changes, refactors, anything touching more than a few files). Agree on the approach before you invest time. Small fixes, typos, and docs improvements can go straight to a pull request.
3. **Say you're working on it.** Comment on the issue so two people don't do the same work.
4. **If a change spans repositories** (for example a new backend endpoint plus a UI change), open an issue or PR in each repo, link them to each other, and say which must be deployed first. The backend and frontend are deployed together.

## Setting up

- **External contributors:** fork the repository, then clone your fork.
- **Maintainers and team members:** branch directly in the repository.

Create your branch from `dev` (frontend and backend) or `main` (`amplify-genai-iac`), not from your own stale copy:

```
git fetch origin
git checkout -b fix/123-short-description origin/dev   # use origin/main for amplify-genai-iac
```

Branch names use a short type prefix, ideally with the issue number: `fix/`, `feature/`, `chore/`, `docs/` (for example `fix/371-requestop-error-passthrough`).

See each repository's README for how to run the project locally.

## Making your change

- **Keep it small and focused.** One logical change per pull request. Don't mix a bug fix with unrelated cleanup, renames, or reformatting; those make review slow and risky. Split them into separate PRs.
- **Follow the surrounding code.** Match existing patterns, naming, and structure. Don't reformat files you aren't changing.
- **Add or update tests** for behavior you change or add, and update documentation when behavior, configuration, or setup changes.
- **No secrets or private data, ever.** Never commit API keys, tokens, passwords, `.env*` files, Terraform `*.tfvars` or state, `var/*.yml` deployment variable files, or real user/customer data. This includes screenshots, test fixtures, and logs. If you accidentally commit a secret, tell a maintainer right away; rotating the secret is required, deleting the commit is not enough.
- **Keep the code organization-agnostic.** Don't hard-code a specific university, company, domain, email address, or internal URL. Use configuration instead.
- **Mind dependencies.** Only add one when it's really needed, prefer well-maintained packages, and keep lockfiles/pinned requirements in sync. Dependency scans run on pull requests.
- **Be careful with breaking changes** (API request/response shapes, DynamoDB or S3 data layout, Terraform resource names, required environment variables or parameters). Call them out in the PR and describe the migration steps.

### Checks to run before you open the PR

**Frontend** (`amplify-genai-frontend`):

```
npm ci
npm run lint
npx vitest run     # or `npm test` for watch mode
npm run build
npm run format     # Prettier (also sorts imports and Tailwind classes)
```

Keep test files next to the code or in a `__tests__` folder. Don't put tests under `pages/`, because Next.js treats files there as routes.

**Backend** (`amplify-genai-backend`): run the unit tests for each service you changed. Services keep their tests in a `tests/` folder (Python tests use `unittest`) and `amplify-lambda-js` uses Node's built-in test runner (`node --test`). Keep Python `requirements*.txt` entries pinned. Never commit `var/*.yml` or anything with real credentials.

**Infrastructure** (`amplify-genai-iac`): run `terraform fmt -recursive` and `terraform validate` in the environment directory you touched (`dev/` or `prod/`). Add any new variable to the matching `terraform.tfvars_sample`. Never commit `*.tfvars` or state. If a change needs `terraform init -upgrade`, a provider bump, or manual steps for existing deployments, say so in the PR.

If you can't run something (for example it needs AWS access), say so in the PR instead of skipping it silently.

## Commits

- Write a short summary line in the imperative mood that says what the commit does, for example `Fix pasted image upload race` or `Forward backend 4xx reasons through requestOp`. Aim for 72 characters or fewer.
- Use the body to explain **why**, not just what, when it isn't obvious.
- You don't need a specific commit-message format (Conventional Commits is optional) and you don't need to squash; maintainers merge PRs with a merge commit.
- Keep your branch up to date with `dev` (merge or rebase) and resolve conflicts before asking for review.

## Opening the pull request

1. **Target `dev`** in `amplify-genai-frontend` and `amplify-genai-backend`. `main` holds released code, and only maintainers merge `dev` into `main` for a release. **In `amplify-genai-iac`, target `main`.**
2. **Title:** a clear, specific, imperative summary. Not `Update file` or `Fixes`.
3. **Fill in the pull request template.** Link the issue with `Fixes #123` (or `Refs #123` if it doesn't fully resolve it), describe what changed and why, and say how you tested it.
4. **UI changes:** include before/after screenshots or a short recording (with no real user data).
5. **Mark it as a Draft** if it isn't ready for review yet, and mark it Ready when it is.
6. **Make sure CI passes.** Failing checks need to be fixed (or explained) before review.
7. **Keep it reviewable.** If a PR grows large, split it up. Include only files that belong to the change (no editor settings, build output, or `.DS_Store`).

## Review and merging

- A maintainer review and at least **one approval** are required before merging into `dev`.
- Respond to review comments by pushing follow-up commits to the same branch, and reply to each comment (or resolve it) when addressed. Please avoid force-pushing after review has started, so reviewers can see what changed.
- Reviews are done by maintainers as time allows. If you haven't heard back in about a week, a polite comment on the PR is welcome.
- Maintainers merge approved PRs. After merge, the linked issue is closed (by `Fixes #123` or by a maintainer).
- Not every contribution will be accepted. A PR may be declined if it doesn't fit the project's direction, and that is not a judgment on you. Discussing the change in an issue first avoids wasted effort.

## You are responsible for what you submit

Whether you wrote it by hand or used tools (including AI coding assistants), you are responsible for the pull request: you should understand every change, have tested it, and be able to explain it during review. Don't submit code you don't have the right to contribute.

## License

By contributing, you agree that your contributions will be licensed under the license of the repository you are contributing to (MIT for the frontend and backend). There is no separate CLA to sign.

## Thank you

Documentation fixes, bug reports with clear reproduction steps, tests, and reviews are all valuable contributions. We appreciate your time.
