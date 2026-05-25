# Contributing to mcp-server-template

Production-ready TypeScript template for Model Context Protocol servers.

## Code of conduct

We adopt the Contributor Covenant 2.1. Read the full policy in CODE_OF_CONDUCT.md.

## Local setup

Clone the repository and install dependencies:

```bash
git clone https://github.com/AI-Native-Agency/mcp-server-template.git
cd mcp-server-template
npm install
```

If `.env.example` exists, copy it to `.env` and supply the required values. Use Node 20.

## Running tests

Execute the full suite with:

```bash
npm test
```

All tests must pass and coverage must meet or exceed 80% before opening a PR. Vitest reports coverage automatically.

## Pull request convention

Use branch names that follow `feat/<slug>`, `fix/<slug>`, or `docs/<slug>`. Write commits in Conventional Commits style (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`). Every PR requires a clear description, a linked issue when applicable, and must pass CI. Limit each PR to one logical change.

## Reporting issues

Open an issue on GitHub. Include reproduction steps, the version of the package, Node version, and environment details.

## License

By contributing, you agree your contributions are licensed under Apache 2.0.
