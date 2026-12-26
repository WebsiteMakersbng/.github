# Contributing to The Website Makers

These shared guidelines are intended to support consistent, safe collaboration. Follow the project-specific README, access rules and approved release procedure where they differ. These guidelines do not modify repository settings or grant deployment permission.

## Workflow

1. Confirm the work item and its acceptance criteria. Use the smallest reasonable scope.
2. Sync the project's default branch, then work in a separate branch such as `feature/short-name`, `fix/short-name` or `docs/short-name`.
3. Keep commits focused and descriptive. Review the diff before committing.
4. Test in a local development environment or approved staging environment. Run the project's configured build, lint and test commands as applicable. Document checks that could not be run.
5. Open a pull request using the shared checklist. Explain the change, testing, risks and release impact.
6. Request review from an authorized teammate or maintainer. Address review feedback and verify the updated diff. Only merge when project-specific requirements and any production-release approval are satisfied.

## Security and confidentiality

- Use only access approved for the project and your current responsibilities.
- Keep credentials, tokens, database connection strings and real client or customer data outside Git. Prefer approved secret storage and example configuration with placeholders.
- Never post confidential information, raw production logs, client credentials or personal data in public issues or pull requests.
- Use parameterized database queries, input validation and server-side authorization where applicable. Avoid disabling security checks to work around a build or deployment error.
- Report suspected vulnerabilities privately through the appropriate approved company or project contact; do not post exploit details or exposed credentials in public issues.
- Do not publish client source code, screenshots or data without the necessary authorization.

## Release safety

- Confirm the target branch and hosting environment. Some projects deploy automatically after changes reach their live branch.
- Treat production merges as a potential release. Coordinate approved timing, verification and rollback before merging a change that could trigger a live deployment.
- Test risky configuration or database changes outside production first. Request separate approval for migrations, environment variable changes and production access changes.
- After an approved release, verify the expected app behavior and health checks. Record the deployed revision and any issue in the appropriate private project documentation.
- If a release fails, notify the responsible team and follow the project's approved rollback procedure. Do not force-push, delete protected branches or change live settings just to make a deployment succeed.

## Documentation

Keep project setup instructions, required environment variable names (not values), architecture notes and troubleshooting steps accurate. Record meaningful fixes in the relevant work item or release notes.

These shared defaults are guidance, not automated controls. Repositories can use their own templates and contribution instructions for project-specific needs.
