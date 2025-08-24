### Source 1: ChatGPT

1) Can commands call other commands?

- short answer: In strict CQRS, no. A command handler is supposed to represent a single business intention (CreateInvoice, CancelOrder)

2) What are API handlers in this case?

- a concept outside CQRS