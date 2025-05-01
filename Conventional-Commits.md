# Conventional Commits

sources:

- https://www.conventionalcommits.org/en/v1.0.0/
- https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13

## Summary Adapted from the Website

The Conventional Commits specification is a lightweight convention on top of commit messages. It provides an easy set of rules for creating an explicit commit history; which makes it easier to write automated tools on top of.

The commit message should be structured as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

The commit contains the following structural elements, to communicate intent to the consumers of your library:

- **fix**: bug fixes
- **feat**: feature work
- **chore**: miscellaneous commits (e.g. modifying .gitignore)
- **docs**: documentation only
- **test**: add additional tests, or correct existing tests
- **style**: don't change the meaning of the code (i.e. whitespace)
- **build**: affect build components like build tool, ci pipeline, dependencies, project version, etc
- **ops**: infrastructure, deployment, etc
- **refactor**: that rewrite/restructure your code, however does not change any API or UI behaviour

Additionally, you can add an ! at the end of the type to indicate a breaking change (e.g. `feat!: restructured payment logic`).

Example code bases which use it:

- https://github.com/angular/angular

### My Personal Thoughts

I like keeping things organized, so the idea of an organized commit system appeals to me. However, when a colleague showed me this, at first, I was skeptical because of the following reasons.

1) **Commits often belong to multiple types**: Commit messages are often messy and combine various types together (e.g. improve documentation of a particular function in the middle of making some other change for the commit).
2) **Additional cognitive load**: Determining commit types adds cognitive load on the developer, and may get confusing at times. 
3) **Rigid type set**: Using a "one-type-set fits all" commit type system may encourage the use of new commit types.
4) **(nitpick) "chore" is a bad name**: I don't like calling things chores, especially if the name's supposed to be used for miscellaneous commits.

However, I have come around with a compromise with my own system adapted from Conventional Commits.

### My Proposed System (Adapted from Conventional Commits)

created: April 2025

Changes compared to Conventional Commits

- replace
    - **chore** -> **misc**
- add
    - **migrate**: when simply moving code (e.g. renaming files)
    - | for unioning multiple commit types (e.g. `feat | docs: added payment module, updated README`)
    - | for unioning multiple scopes for types (if you must use scopes)
- maybe add
    - **types**: e.g. for commits that just add typescript types such as `types: added types for DependencyInjectionContainer`
        - idea: instead use feat(types)?
- generally avoid scoped types such as `fix(database)` since you want to have a one-word description for the scope, and it is not standardized and may be inconsistent from commit to commit. Maybe I can standardize it in the future, but for now, I avoid it for simplicity.
    - scoped type examples that should be fine: `fix(tests)`, `fix(logic)`, `fix(logic,tests)`
- use aliases: gc-___, where ___ is e.g. gc-snap (avoid naming conflicts)
- optional: add branch ticket name to beginning of commits (via a script)
  - e.g. [tool-5867] feat: work in progress

### Aliases for Git Commit

- date added: May 1, 2025
- Source: https://github.com/herougo/ProgrammingEnvironments/blob/master/DisorganizedAfterWork3/new/aliases/public/git/conventional_commit_git_aliases

```
alias gc-fb='echo "fix: bug(s) fixed"'
alias gc-tag='git commit -am "build: updated tag"'
alias gc-mm='git commit -am "misc: merged master"'
alias gc-lint='git commit -am "style: lint fixes"'
alias gc-mc='git commit -am "misc: resolved merge conflicts"'
alias gc-dep='echo "build: Ran poetry update"'
alias gc-ft='git commit -am "fix: getting tests to pass (complete)"'
alias gc-clean='git commit -am "misc: various code cleaning"'
# gc-clean: removing log statements, tidying up code
alias gc-test='git commit -am "test: added test case(s)"'
alias gc-ft-wip='git commit -am "fix: getting tests to pass (work in progress)"'
alias gc-migrate='echo "migrate: moved ____"'
alias gc-docs='git commit -am "docs: improved documentation"'

alias gc-pr1-start='git commit -am "fix: addressing PR round 1 comments (START)"'

alias gc-pr='git commit -am "fix: addressing PR comments"'
alias gc-pr1='git commit -am "fix: addressing PR round 1 comments"'

alias gc-draft1='git commit -am "feat: feature code complete (draft 1)"'
```

### Example commit message history

```
feat: work in progress
feat: feature code complete (draft 1)
test: added test case(s)
fix: getting tests to pass (work in progress)
fix: updated test snapshots
fix: getting tests to pass (complete)
misc: various code cleaning
style: lint fixes
fix: addressing PR round 1 comments (START)
fix: addressing PR round 1 comments
style: lint fixes
misc: small change
```

Criticism

- What if a PR comment asks for some extra documentation? The addressing commit message only uses the "fix" type.
    - possible solution: instead of using an alias, use dedicated scripts for each command which allows for overriding the type and message

### Further Decisions

1) Use 4 spaces after the : maybe?
2) Should I use scope in the types? -> Just simple ones like fix(test)?
3) Maybe extract "pr" (for addressing pr comments) into its own type?