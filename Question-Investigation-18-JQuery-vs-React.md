Questions

1) Pros and cons of migrating from jquery to react
2) How is state managed in JQuery-based applications?

## 1) Pros and cons of migrating from jquery to react

Source: ChatGPT

Advantages

1) Predictable state management (Jquery's state is implicit and scattered (globals, DOM, hidden inputs, etc)
2) Better structure as the app grows (React encourages reusable UI units)
3) Easier large-scale refactoring (React components are isolated, typed, and refactor friendly)
4) Modern tooling

Disadvantages

1) High migration cost (it's a rewrite of mental models)
2) More upfront complexity for adding new features
3) Overkill for simple pages
4) Partial migrations can be awkward

## 2) How is state managed in JQuery-based applications?

Source: ChatGPT

1) (Client) Global variables
2) (Client) On the DOM (hidden elements, CSS classes like is-active, etc)
3) (Client) localStorage, sessionStorage, and cookies
4) (Server) Session