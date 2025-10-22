### Intro

Derived from [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
For the moment I am proposing to keep the next convention.

### For branches
Name your branch:
-  `fix/[branch name]` if it has being following the issue related to fixing something in the project.
- `feat/[branch name]` if it has being following the issue related to introducing some new feature.
- `testing/[branch name]` if it has being following the issue related to covering existing functional with tests.

### For commits:
Your commit message should follow next format:
- `fix: [scope] | [commit message]` to commit some fix
- `feat: [scope] | [commit message]` to commit some changes related to the new feature
- `testing: [scope] | [commit message]` to commit tests (here scope represents target of the tests).
Although `[scope]` is an option but highly welcomed.
