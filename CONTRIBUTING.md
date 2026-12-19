# Contributing to `fj-daogen` (Mars)

Thank you for considering contributing to **Mars (`fj-daogen`)**!
This guide takes inspiration from the [Fugerit `fj-doc` CONTRIBUTING.md](https://github.com/fugerit-org/fj-doc/blob/main/CONTRIBUTING.md) and outlines how to contribute cleanly.

## Code of Conduct

Please review and follow the [Code of Conduct](CODE_OF_CONDUCT.md) in all project interactions.

## Ways to Contribute

- **Report bugs or unexpected behavior:** Open a GitHub issue with clear reproduction steps, Java/Maven versions, and relevant configuration snippets (never include credentials or internal URLs).
- **Suggest enhancements or documentation fixes:** Open an issue or discuss significant architectural changes before submitting large pull requests.
- **Submit Pull Requests:** Bug fixes, tests, generator improvements, and documentation updates are welcome.

## Development Setup

- **Java runtime compliance:** Java 8+ (check `java-version-compliance` in [pom.xml](pom.xml))
- **Build environment:** Java 11+ and Apache Maven 3.9.0+
- **Run build & tests:**

```bash
mvn clean test
```

For full packaging across all modules (`fj-daogen-base`, `fj-daogen-maven-plugin`, `fj-daogen-sample`, `fj-daogen-tool`):

```bash
mvn clean install
```

## Pull Request Guidelines

- **Branching:** Branch from `main` and keep each pull request focused on a single concern.
- **Surgical diffs:** Avoid reformatting unrelated files or changing line endings unnecessarily.
- **Tests:** Add or update unit tests for behavioral changes.
- **Documentation:** Update the relevant files under [src/docs/](src/docs/index.md) (and [CHANGELOG.md](CHANGELOG.md) when appropriate) if your change affects configuration attributes, generators, or plugin parameters.
- **Public repository hygiene:** Never commit local IDE settings with machine-specific paths, tokens, credentials, or secrets.
- **Security:** Do not open public issues for security vulnerabilities; report them privately to the maintainers (`m@fugerit.org`).

## Commit Messages (Conventional Commits)

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional scope>): <short imperative summary>
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `chore`, `ci`.

Examples:
- `docs: update maven plugin parameter reference`
- `fix(base): preserve custom field name mapping`
- `build(deps): bump org.fugerit.java:fj-bom`

## AI-Assisted Contributions

AI coding assistants are permitted, subject to the following rules:

1. **Human accountability:** You remain fully responsible for reviewing, verifying, and testing every line submitted in a pull request.
2. **Transparency / Attribution:** Briefly note AI assistance in the commit message body or PR description (for example, `AI Assistance: <brief description of how the AI tool helped>`). Do not use `Co-authored-by:` trailers for AI tools.

## License

By contributing to `fj-daogen`, you agree that your contributions will be licensed under the [Apache License, Version 2.0](LICENSE).
