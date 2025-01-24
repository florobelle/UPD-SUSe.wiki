Welcome to the UPD-SUSe wiki!

# Naming Conventions

### Branch Naming Convention for naming branches.

Format: `<category>/<description-kebab-case>`

Categories:

1. `feature`: is for adding, refactoring or removing a feature
2. `bugfix`: is for fixing a bug
3. `hotfix`: is for changing code with a temporary solution and/or without following the usual process (usually because of an emergency)
4. `test`: is for experimenting outside of an issue/ticket

Example: `feature/add-student-status-icon`

### Follow Conventional Commits for naming commits.

Format: `<type>(<optional scope>): <description>`
Types:

1. `feat`: Commits that add or remove a new feature
2. `fix`: Commits that fix a bug
3. `refactor`: Commits that rewrite/restructure your code, however do not change any API behavior
4. `perf`: Commits that improve performance (special refactor commits)
5. `style`: Commits that do not affect the meaning (white-space, formatting, missing semi-colons, etc.)
6. `test`: Commits that add missing tests or correct existing tests
7. `docs`: Commits that affect documentation only
8. `build`: Commits that affect build components like build tool, CI pipeline, dependencies, project version, etc.
9. `ops`: Commits that affect operational components like infrastructure, deployment, backup, recovery, etc.
10. `chore`: Miscellaneous commits (e.g., modifying .gitignore)

Examples:
`chore: init` or `feat(admin): add admin status icon`

### Folow PR Naming Guide for naming and creating PRs.

Format: `<Keyword>[Feature Name]`

1. `Add`: Create a capability e.g. feature, test, dependency
2. `Remove`: Remove a capability e.g. feature, test, dependency.
3. `Refactor`: An update to existing code and/or refactoring
4. `Bugfix`: Fix an issue e.g. bug, typo, accident, misstatement
5. `Bump`: Increase the version of something e.g. dependency.
6. `Build`: Change only to the build process, tooling, or infra
7. `Document`: A change to documentation only
8. `Localize`: String and localization only related changes
9. `Revert`: Reverting a previous commit

Relevant Sites: [GitHub Markdown](https://gist.github.com/nikhilnayyar002/7a35e653d3d590e317c829243e73b110)
