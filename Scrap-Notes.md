## My Git Commit Style (Inspired by Conventional Commits)

Sources:

- https://www.conventionalcommits.org/en/v1.0.0/
- https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13

Aliases

```bash
# OLD commit message types
alias gc-sc='misc: small change'
alias gc-snap='fix: updated test snapshots'
alias gc-wip='feat: work in progress'
alias gc-bug='fix: bug(s) fixed'
alias gc-tag='build: updated tag'
alias gc-mm='misc: merged master'
alias gc-mc='misc: resolved merge conflicts'
alias gc-ft='fix: getting tests to pass (complete)'
alias gc-pr1='fix: addressing PR round 1 comments'

alias gc-lint='clean: lint changes'
alias gc-clean='clean: various code cleaning'
# - e.g. remove debug statements

# NEW commit message types
alias gc-draft1='feat: feature code complete (draft 1)'
alias gc-test='test: added test case(s)'
alias gc-ft-wip='fix: getting tests to pass (work in progress)'
alias gc-pr1-start='fix: addressing PR round 1 comments (start)'
alias gc-migrate='migrate: moved some code without changes (i.e. simple copy-paste)'

alias gc-docs='clean: improved documentation'

alias gc-dep='echo "build: Ran poetry update ___"'
```

Conventional commits

- fix: bug fixes
- feat: feature work
- chore: miscellaneous commits
- docs: documentation only
- test: add additional tests, or correct existing tests
- style: don't change the meaning of the code (i.e. whitespace)
- build: affect build components like build tool, ci pipeline, dependencies, project version, ...
- ops: infrastructure, deployment, etc
- refactor: that rewrite/restructure your code, however does not change any API behaviour

New

- misc: miscellaneous (multiple types) code (replacement for chore)
- migrate: simply migrating code (no additional changes)
- clean: lint, documentation, or simple refactoring to improve quality of code, but not drastically change behaviour

Cons

- what if a commit includes style and feat?
- What if bug fix with test fix?

Situations

Example commit message history

1) feat: work in progress
2) feat: feature code complete (draft 1)
3) test: added test case(s)
4) fix: getting tests to pass (work in progress)
5) fix: updated test snapshots
6) fix: getting tests to pass (complete)
7) misc: code cleaning
8) clean: lint fixes
9) fix: addressing PR round 1 comments (START)
10) fix: addressing PR round 1 comments
11) clean: lint fixes
12) misc: small change