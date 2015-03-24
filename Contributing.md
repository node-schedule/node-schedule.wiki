# Contribution Guidelines

## Rules

### Found a bug?

1. **Fork** this repo
2. Create a new branch from `master` to work in
3. **Add tests** if needed
4. Make sure your code **lints** by running `npm run lint`
5. Make sure your code **passes tests** by running `npm test`
6. Submit a **pull request** against the `master` branch

### New feature?

1. **Fork** this repo
2. Create a new branch from `develop` to work in
3. **Add tests** to as needed
4. Make sure your code **lints** by running `npm run lint`
5. Make sure your code **passes tests** by running `npm test`
6. Submit a **pull request** against the `develop` branch

There are a few basic ground-rules for contributors:

1. **No `--force` pushes** or modifying the Git history in any way.
2. **External API changes and significant modifications** should be subject to a **pull request** to solicit feedback from other contributors.
3. Use a non-`master` branch for ongoing work.
4. Adhere to existing code style as much as possible.
5. Run `npm run lint` locally to ensure that your code lints.
6. Finally, run `npm test` locally before submitting your PR to catch easy-to-miss issues.

## Releases

Declaring formal releases remains the prerogative of the project maintainer.