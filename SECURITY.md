# Security Policy

Thank you for helping keep Progredi Systems and the people who use our products safe.

## Reporting a vulnerability

Please do not open a public issue, discussion, or pull request for a security problem.

Email **security@progredisystems.com** with a subject line that starts with `[SECURITY]`, and include:

- the affected product, repository, or URL
- what the issue is and what an attacker could do with it
- steps to reproduce, or a proof of concept
- any fix you would suggest

We will acknowledge your report, keep you informed while we investigate, and tell you when it is resolved.

While you research, please do not access, change, or delete data that is not yours, and give us a reasonable chance to fix the issue before you disclose it publicly.

## How we handle known vulnerabilities

Fixing known vulnerabilities is routine work for us, and most of it is automated.

- **Dependencies.** Dependabot watches our product repositories. When an advisory affects a dependency, a security update pull request opens. Routine patch and minor updates arrive in monthly groups. Updates that pass our test suites are merged one at a time; major-version upgrades and build-tooling changes wait for a person.
- **Container images.** Images in our container registry are scanned for known vulnerabilities when they are pushed, and scanned again as new advisories are published. A daily job checks the images running in production and tests whether rebuilding them with current operating-system packages would clear what was found. We then ship the fix by rebuilding from source. Older images are archived so they cannot be deployed by mistake.
- **Servers.** Operating-system security updates are installed on a weekly maintenance schedule, and a recent snapshot is kept to roll back to.
- **Alerts.** Findings go to a dedicated security mailbox. A daily report flags new high-severity findings that have a fix, and a weekly summary covers the rest.

We don't publish fix timelines for individual findings. If you reported an issue, we will tell you when it is fixed.
