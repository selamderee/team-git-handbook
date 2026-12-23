# Git Branching

Branching lets developers isolate new features, bug fixes, or experiments from the main codebase.
Instead of risking broken code on `main`, each contributor works on a dedicated feature branch.
Once tested and reviewed, changes are merged back into the main branch via a Pull Request.
Good branch naming (such as `feature/branching`) keeps team history readable and organized.
In shared repositories, syncing branches regularly with `main` reduces integration surprises.

## Example Commands
- `git switch -c feature/branching`
- `git branch -d feature/branching`

## Tip
Delete merged local and remote feature branches after pull requests are merged.
