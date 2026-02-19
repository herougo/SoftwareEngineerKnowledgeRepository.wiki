## Job Hunting

- aspects of a good portfolio project (https://www.youtube.com/watch?v=oC483DTjRXU)
  - design pattern, clean UI, CRUD functionality, authentication and authorization, database, solve a business problem

## JavaScript

**Delegated event handler**: e.g. onclick which is handled higher up in the DOM (e.g. handle click of the datatable and in the handler determine whether the button was clicked).

Inline onclick is a bad practice because

1) (According to me) It forces you to define globally-accessible functions to work, which then usually require introducing global variables.

## Other

Youtube Video: Why Spaghetti Code Beat Clean Architecture ([link](https://www.youtube.com/watch?v=zZW1ZaYxi8M))

- This video told a story of a messy spaghetti code base was rewritten to use clean architecture, which failed spectacularly
- Root cause of the problem: a dismissive, overconfident lead who prioritized clean code quality over other things like metrics and caching (scalability concerns)
- Code quality is only 1 pillar in good software. Other pillars include the following.
    - observability (metrics I think?)
    - database design
    - infrastructure
- youtube comment: "This is not clean vs spaghetti. This is ego vs scalability testing."

Say we have the src (typescript) and dist folders for webpack. Does it make sense to have an intermediate folder called "intermediate", where the build script translates typescript into javascript in the intermediate folder, then webpack only looks at the intermediate folder?

- ChatGPT: Not usually, you now have:
    - Extra build step
    - Slower builds
    - Two copies of JS
    - More configuration complexity

## Microfrontends

Questions

1) How does it work in code?
2) What is Module Federation?

## Questions

1) What does import "./styles.css" actually do?