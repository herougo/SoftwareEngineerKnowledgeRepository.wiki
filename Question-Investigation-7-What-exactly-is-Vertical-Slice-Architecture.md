### Source 1: ChatGPT

Questions

1) What's the difference between software architecture and folder structure?

  - Learnings:
    - Software Architecture focuses on:
      - System components (e.g., UI layer, business logic, data layer, external services).
      - Communication patterns (e.g., REST API, message queues, events).
      - Design paradigms (e.g., layered architecture, microservices, event-driven).
      - Non-functional requirements (scalability, performance, maintainability, security).
    - Folder Structure focuses on:
      - Where code is placed in the file system

2) Take the vertical slice architecture. What makes it more than a simple folder structure?

Main point: features as folders vs individual units (high cohesion, low coupling between features)

Aspect | Just a Folder Structure | Vertical Slice Architecture
-- | -- | --
Organization | Files grouped together for convenience | Features grouped as autonomous units
Boundaries | No enforced isolation between features | Strong boundaries, controlled dependencies
Coupling | Risk of cross-feature leakage | Promotes loose coupling, high cohesion
Evolution | Refactors into spaghetti if unchecked | Encourages scaling by adding new slices, not modifying existing ones
Conceptual model | Navigation aid | Architectural principle of how the system evolves

So the essence is:
👉 Folder structure = where code lives.
👉 Architecture = the rules and principles that dictate why code lives there, how it interacts, and how the system evolves safely.

3) Suppose I organized my code base at a high level by feature folders. In what cases would this not be considered vertical slice architecture?

```
Suppose I organized my code base at a high level by feature folders like so.
features
- to_do_items
  - controllers
  - validators
  - repositories
  - entities
  - services
  - core
- settings
  - ...
In what cases would this not be considered vertical slice architecture?
```

Answers

- Closer to VSA: features/to_do_items/add, features/to_do_items/get
- In VSA, each slice should be as self-contained as possible. If your to_do_items feature depends heavily on a shared core service or tightly couples with other features (e.g., settings), then you’re leaning back toward a layered monolith.
- Shared libraries/utilities are fine, but the business logic of one slice should not require peeking into another slice’s internals.

4) I would like to implement a vertical slice architecture for my JIRA clone dashboard application. What if I have queries/commands in feature X and Y, and they need to be used as dependencies for a new feature Z?

Possible Solutions:

- User a Mediator pattern (preferred)
- Extract Shared Logic into a Lower-Level Service/Library
- Duplication (e.g. small queries like GetUserById)
- Move sequential logic higher up (e.g. to a controller)
