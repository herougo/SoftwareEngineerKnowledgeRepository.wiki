## PR Process Guidelines

Reviewing Code Ideas from Me

- leave comments in a nice way
  - suggested
    - "I'd recommend making this magic variable a global constant." or "I think this magic variable should be a global constant."
    - "There is an unnecessary amount of computation occurring by zipping and unzipping the lists. Can you fix that?"
    - "Why is this line here? This isn't actionable, I'm just asking for clarity."
  - not recommended
    - "Make this magic variable a global constant."

Submitting code - Clement - https://www.youtube.com/watch?v=1Ge__2Yx_XQ

- minimize the amount of code you submit in 1 code review (ideally 10-100)
  - large code diffs become very difficult to review
  - if the feature requires lots of changes, break it up into multiple PRs
- leave a good description (e.g. describe the context/learnings behind a bug investigation, screenshots for frontend changes, include commands used to run generated code, etc)
- consider pre-emptive comments in PR for non-obvious parts of the changes to help the reviewer

Reviewing Code - Clement - https://www.youtube.com/watch?v=1Ge__2Yx_XQ

- communicate well (e.g. explain well in your feedback, make it clear how much you want the change, etc)
- know what the approve procedure is (e.g. approve only after comments addressed)
- know when to take discussion offline

## Example PR comments

- basic
  - magic variables
  - unecessary computation (ie unzip dict and back)
  - changing a function and forgetting to update other places that use it
  - hacky solution (the tests pass, but it does not address the real feature)
  - mistake of using `thing.get('stuff', '')` instead of `(thing.get('stuff') or '')`
- hard to read
  - missing comments
  - overly pythonic
  - PR usually cap length at 50-200 (otherwise split into separate PRs)
  - long variable names instead of a comment
  - when reading a test case, you should be able to understand it wuthout going to helper functions
    - possibly bad: assertEqual in helper function
  - pretty print json in snapshot for easier readability
- code style
  - not use snapshot for small arrays (easier review and prevents the snapshot files getting clogged)
- specific
  - modifying protos is wrong

## Clean Code Guidelines

Web Dev Simplified (https://www.youtube.com/watch?v=5B587bQ-TNg)

- JavaScript: avoid nested callbacks and use promise and wait
- look for repeated code and generalize
- example: separate save_user and validate_user into separate functions

Clem 1 (https://www.youtube.com/watch?v=HcijbAI4eB0)
- name class variables which leaves little ambiguity for the type (e.g. expired to is_expired or expiry_date_string)
- break complicated conditions into human-readable steps ([example](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Good-Coding-Practices-Clem-1-2-example))
- avoid negative boolean names (e.g. is_not_blocked)

Clem 2 (https://www.youtube.com/watch?v=OHQoytCkQUY)
- prefer if then continue instead of indenting an else block
- consistency (e.g. naming variables button vs btn)
- add comments for logic that may not make sense at first glance (e.g. weight JS tricks to get desired behaviour)

Nick Chapsas guidelines (C#) (https://www.youtube.com/watch?v=gyrSiY4SHxI)

3. treating primitive obsession with ValueObjects (C#)
   - e.g. Temperature should not be a double, it should be a ValueObject which throws an exception if it is below absolute zero
   - ValueObject comparison uses values and not the references
4. Consider replacing dictionaries with custom classes built specifically for that purpose
5. One dot per line ([example](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Good-Coding-Practices-Nick-5-example))
   - easier debugging
6. Don't abbreviate
   - bad: cpm class variable (should be class_per_mille)
   - redundant: UserService.addUser() (I personally disagree with this specific example)
7. keep entities small: be wary of class files with more than 250 lines.

[SOLID](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Good-Coding-Practices-SOLID) (descriptions below from Wikipedia)

- Single-responsibility principle: "There should never be more than one reason for a class to change." In other words, every class should have only one responsibility.
- Open–closed principle: "Software entities ... should be open for extension, but closed for modification."
- Liskov substitution principle: "Functions that use pointers or references to base classes must be able to use objects of derived classes without knowing it." See also design by contract.
- Interface segregation principle: "Many client-specific interfaces are better than one general-purpose interface."
- Dependency inversion principle: "Depend upon abstractions, [not] concretions."

## Folder Structure

### Django

See https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Django-Folder-Structure

### Other

See https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Software-Architecture

### React

Source: Web Dev Simplified ( https://www.youtube.com/watch?v=UUga4-z7b6s )

Beginner

- src
  - components
  - hooks
  - utils

Intermediate

- public
- src
  - assets (global.css, logo.svg, images, etc)
  - components
    - form
    - ui
  - context
  - data (json)
  - hooks
  - pages
    - Home
    - Login
    - Settings
    - Signup
  - utils

Advanced

- public
- src
  - assets
  - containers (NEW)
  - components
  - context
  - data
  - features
    - authentication (folder structure is same as src minus what you don't need)
      - containers (NEW)
      - components
      - hooks
      - services
      - index.js (when importing from src/features/authentication/..., import from this file instead)
    - todos
      - ...
  - hooks
  - layouts (e.g. navbar, page container, sidebar, etc)
  - lib (i.e. facade for things like fetch)
  - pages (Home.js, Login.js, Settings.js, Signup.js)
  - services (i.e. API integration such as logging analytics)
  - utils

Comments

- Change(s) to the advanced folder structure
    - added containers (see [this article](https://dev.to/serifcolakel/best-practices-for-writing-clean-react-code-with-examples-4b90))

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

## Rejected

Nick Chapsas

- don't throw exceptions, return a result instead (https://www.youtube.com/watch?v=a1ye9eGTB98)
  - Youtube comment quote: "I've tried this approach in a production system. The code rapidly becomes unwieldy because you have to check the result at every exit and if the return type of the calling method is different you have to transform that result as well. The deeper the call stack, the more overhead / boiler plate / noise you add to the code purely to avoid throwing an exception. I don't think the maintenance overhead is worth the trade-off unless you desperately need the  performance. I went with throwing useful exceptions and mapping them to problem details in middleware. It was easy to understand and follow and even easier to use and maintain the surrounding code in the call stack."

Nick Chapsas guidelines (C#)

1. At most 1 level of indentation (e.g. 1 if block, but no nested if blocks)
2. Don't use else ??
7. keep entities small
   - what people say
     - keep classes under 100-150 lines
     - keep folders at at most 10 files
     - keep functions/methods under 10 lines
     - keep classes under 5 methods
   - his opinion (not rejected)
     - do what you want as long as you don't violate single responsibility rule
     - be wary of class files being > lines
8. no classes with more than 2 instance variables
9. No getters/setters/properties

## Undecided

- place for utils which should be private to that package
