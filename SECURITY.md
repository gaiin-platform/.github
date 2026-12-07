# Security Policy

This policy covers all Amplify GenAI repositories in the `gaiin-platform` organization (frontend, backend, and infrastructure-as-code).

## Reporting a vulnerability

If you discover a vulnerability in the code, its dependencies, or any other component of an Amplify repository:

1. **Do not disclose it publicly.** Please don't open a public issue, discussion, or pull request, or post about it elsewhere. Public disclosure puts everyone running Amplify at risk.
2. **Report it privately using GitHub's private vulnerability reporting.** Open the affected repository's **Security** tab and click **Report a vulnerability** (direct links: [frontend](https://github.com/gaiin-platform/amplify-genai-frontend/security/advisories/new), [backend](https://github.com/gaiin-platform/amplify-genai-backend/security/advisories/new), [iac](https://github.com/gaiin-platform/amplify-genai-iac/security/advisories/new)). Only the maintainers can see your report. Include:
   - The affected repository, component, and version or commit
   - Steps to reproduce the issue
   - The potential impact
   - Any mitigation or workaround you know of
3. **Allow time for a response.** We'll acknowledge your report and give an estimated time frame for a fix as soon as we can. Please cooperate with any follow-up questions.
4. **Wait to disclose until a fix is available.** Once the issue is resolved, we may publish details and credit you if you wish.

## Reporting exposed secrets

If you find an API key, password, token, or other secret in a repository, in its history, or in a pull request:

1. Don't use it or share it.
2. Report it privately through the repository's **Security** tab → **Report a vulnerability** (see above), with where you found it and any known risk.
3. Wait for further instructions. The owner of the secret must rotate it; removing it from the repository is not enough.

## Responsible disclosure

We encourage responsible disclosure. If you follow this policy, we will work with you to understand and fix the problem and will not take legal action against you for good-faith research.

## Fixes and updates

When a vulnerability is confirmed we will work on a patch or mitigation, keep the reporter informed of progress, and document the fix in the release notes or changelog. We credit reporters who want to be acknowledged.

## Contributing security fixes

Security improvements are welcome. Please report vulnerabilities privately first (see above) rather than opening a public pull request that reveals the issue. For general hardening that is not a vulnerability, follow the normal [contributing guide](CONTRIBUTING.md) and mention in the PR that it addresses security.
