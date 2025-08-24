### Source 1: ChatGPT

1) Can commands call other commands?
    - short answer: In strict CQRS, no. A command handler is supposed to represent a single business intention (CreateInvoice, CancelOrder)

2) What are API handlers in this case?
    - a concept outside CQRS

3) I was told that in vertical slice architecture, UserRepository should be broken up into UserCreateRepository, UserUpdateRepository, etc. Doesn't this bloat the amount of dependencies in dependency injection?
    - Strict CQRS: A query should never mutate domain state.
    - Pragmatic CQRS: Logging, telemetry, and metrics are acceptable side effects as long as they don’t alter the domain model.