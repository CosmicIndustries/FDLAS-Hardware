# Rollback

| Point | Commit |
|---|---|
| Before the docs files | `44874b8` |
| Before the rename to Flight Dynamics and Loads Analysis System | `4b65a79` |
| Initial commit | `52e22a8` |

Undo one change: `git revert <commit>`. Inspect an older state: `git switch -c check <commit>`. Resetting `main` and force-pushing needs an explicit OK.
