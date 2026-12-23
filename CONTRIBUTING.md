# Contributing to JC Foundry

Thank you for your interest in contributing to JC Foundry.

JC Foundry develops and maintains software applications, websites, reusable packages, development tools and supporting infrastructure.

Contributions that improve the quality, reliability, accessibility, security and maintainability of our projects are welcome where appropriate.

## Before Contributing

Before starting any work, please:

- Review the repository's README and available documentation.
- Review any repository-specific contribution guidelines.
- Check existing issues and pull requests for related work.
- Familiarise yourself with the existing architecture and development conventions.
- Review the applicable licence and any contribution restrictions.

Individual repositories may establish additional requirements or restrict external contributions entirely.

Repository-specific contribution guidelines take precedence over this document.

## Types of Contributions

Depending on the repository, contributions may include:

- Bug fixes.
- Documentation improvements.
- Accessibility improvements.
- Performance improvements.
- Unit and integration tests.
- Dependency maintenance.
- Code quality and maintainability improvements.
- New features and functionality.

For significant changes, architectural modifications or new features, please open an issue to discuss the proposal before beginning development.

This helps establish whether the proposed change aligns with the project's direction and avoids unnecessary duplication of work.

## Reporting Issues

When reporting an issue, please use the appropriate issue template where available.

Include sufficient information to understand and reproduce the problem, including relevant versions, configuration details and expected behaviour.

Please review our [Support Guidelines](https://github.com/JC-Foundry/.github/blob/main/SUPPORT.md) for further information.

Security vulnerabilities must be reported privately in accordance with our [Security Policy](https://github.com/JC-Foundry/.github/blob/main/SECURITY.md).

## Development Workflow

### 1. Prepare Your Environment

Follow the setup instructions provided within the relevant repository.

External contributors should fork the repository and create a working branch within their fork.

Contributors with direct repository access should create a separate working branch in accordance with the repository's branching strategy.

### 2. Create a Working Branch

Where compatible with the repository's development workflow, use a descriptive branch name.

Examples include:

- `feature/user-preferences`
- `fix/incorrect-validation-message`
- `docs/installation-guide`
- `refactor/configuration-service`
- `test/transaction-service`
- `chore/dependency-updates`

Avoid making unrelated changes within the same branch.

### 3. Implement Your Changes

Contributions should follow the existing architecture, coding conventions and project structure.

Please:

- Keep changes focused on the intended objective.
- Prefer clear, readable and maintainable implementations.
- Reuse existing functionality and shared components where appropriate.
- Avoid unnecessary complexity and premature abstraction.
- Preserve existing behaviour unless explicitly changing it.
- Maintain backwards compatibility where reasonably possible.
- Consider accessibility, performance and security implications.
- Update relevant documentation when behaviour or configuration changes.
- Keep comments concise and explain non-obvious decisions where necessary.

Avoid unrelated formatting changes, large-scale rewrites and unnecessary modifications to existing functionality.

### 4. Dependencies

New dependencies should be introduced only where they provide a clear benefit to the project.

Before introducing a dependency, consider:

- Existing functionality that may already satisfy the requirement.
- Maintenance and long-term support.
- Security and reliability.
- Compatibility with existing dependencies.
- Licensing requirements.
- Additional runtime or deployment requirements.

Significant dependency changes should be discussed before implementation.

Include any necessary dependency manifest and lock file changes within the same pull request.

### 5. Testing and Verification

Contributors are expected to verify their changes before submitting a pull request.

Where applicable:

- Confirm the project builds successfully.
- Run existing automated tests.
- Add or update tests for new and changed behaviour.
- Verify relevant edge cases and failure scenarios.
- Confirm existing functionality remains operational.
- Verify database migrations and configuration changes.
- Check responsive layouts and accessibility for user interface changes.
- Review the final changes for unintended modifications.

Clearly identify any verification steps that could not be completed and explain why.

## Code Quality

Contributions should remain consistent with the conventions established within each repository.

General expectations include:

- Meaningful and descriptive naming.
- Consistent formatting.
- Appropriate separation of responsibilities.
- Explicit error handling where required.
- Appropriate input validation.
- Minimal duplication.
- Maintainable and testable implementations.

Existing repository configuration, formatting rules and static analysis requirements should be respected.

## Security and Sensitive Information

Never commit or submit:

- Passwords or authentication credentials.
- API keys, access tokens or private keys.
- Production connection strings.
- Certificates containing private key material.
- Personal or confidential client information.
- Sensitive infrastructure configuration.
- Production database exports.
- Local environment configuration containing sensitive information.

Use the project's established configuration and secret management mechanisms.

Ensure that screenshots, logs, test data and supporting documentation are appropriately sanitised before submission.

## AI-Assisted Contributions

The use of AI-assisted development tools is permitted unless otherwise specified by the repository.

Contributors remain responsible for all submitted work, including code, documentation and tests generated or modified using AI-assisted tools.

Contributors must:

- Understand the changes they submit.
- Review generated content for correctness and suitability.
- Verify functionality and compatibility.
- Respect applicable licensing and intellectual property requirements.
- Protect confidential information and sensitive data.
- Ensure generated changes follow the project's existing conventions.

AI assistance does not remove the requirement for appropriate testing, review and verification.

## Commit Messages

Use clear and descriptive commit messages that explain the purpose of the change.

Conventional Commits are encouraged where compatible with the repository's existing practices.

Examples include:

- `feat: add configurable notification preferences`
- `fix: correct transaction validation`
- `docs: update installation instructions`
- `refactor: simplify configuration handling`
- `test: extend payment processing coverage`
- `chore: update development dependencies`
- `ci: improve workflow validation`

Keep commits logically grouped and avoid combining unrelated changes.

## Pull Requests

All contributions should be submitted through a pull request unless an alternative process has been explicitly agreed with the project maintainer.

Pull requests should:

- Target the appropriate branch.
- Provide a clear and descriptive title.
- Explain the purpose and scope of the changes.
- Reference related issues where applicable.
- Describe how the changes have been tested.
- Identify any breaking changes.
- Document new configuration or deployment requirements.
- Include screenshots for relevant user interface changes.
- Identify any known limitations or outstanding work.

Use the repository's pull request template where available.

All applicable automated checks and repository protection requirements must be satisfied before merging.

## Review Process

Contributions are reviewed at the discretion of the project maintainer.

During review, contributors may be asked to:

- Clarify implementation decisions.
- Address identified issues.
- Improve test coverage.
- Update documentation.
- Resolve merge conflicts.
- Revise the proposed implementation.

Please respond constructively to feedback and keep discussions relevant to the proposed changes.

Submitting a contribution does not guarantee its acceptance or inclusion in a future release.

JC Foundry may decline contributions that conflict with project objectives, architectural decisions, security requirements, commercial obligations or long-term maintenance considerations.

## Licensing and Intellectual Property

Each repository is governed by its own applicable licence and intellectual property terms.

Public availability of source code does not, by itself, establish permission to commercially exploit, redistribute or modify that software beyond the rights otherwise granted.

Before submitting a contribution, ensure that:

- You have the necessary rights to submit the work.
- The contribution complies with the repository's applicable licence.
- Any third-party material is appropriately licensed and attributed.
- The contribution does not contain proprietary or confidential material submitted without authorisation.

Where a repository does not specify contribution or licensing terms, please contact the project maintainer before submitting code.

Additional contribution agreements may be required for certain projects.

## Community Standards

All contributors are expected to communicate respectfully, professionally and constructively.

Please follow the [Code of Conduct](https://github.com/JC-Foundry/.github/blob/main/CODE_OF_CONDUCT.md) when participating in discussions, issues, pull requests and other project-related interactions.

## Contact

For general enquiries or clarification regarding contribution requirements, please use the relevant repository's available communication channels or visit the JC Foundry website.

**Website:** [www.jcfoundry.co.uk](https://www.jcfoundry.co.uk)

---

Thank you for contributing to JC Foundry.