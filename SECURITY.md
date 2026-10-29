# Security policy

## Reporting a vulnerability

Please do not open a public issue for a suspected security vulnerability.
Contact the maintainers privately with:

- A short description of the issue and its impact.
- Reproduction steps or a minimal proof of concept.
- The affected commit, package, or deployment configuration.
- Any suggested mitigation.

Until a private reporting address is configured, use a private GitHub security
advisory for the repository. Do not include secrets or real user media in a
report.

## Deployment basics

- Keep `.env.local` and provider credentials out of version control.
- Use separate database and storage credentials for development and production.
- Restrict object-storage permissions to the bucket Clip Panda needs.
- Put the web app and worker behind HTTPS in production.
- Review the data-retention and terms policies of any AI or media provider you configure.
