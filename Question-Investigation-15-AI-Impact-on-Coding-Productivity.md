## Questions

1) What proportion of the shipped PRs can be created with AI?
2) What proportion of JIRA tasks can receive a significant productivity boost from AI?
3) How can I maximize productivity using AI in my workflow?
4) I hear claims like an Anthropic employee doesn't type code anymore and only uses AI. What is hype and what is truth?

## Articles / Studies

https://www.softwareseni.com/why-ai-coding-speed-gains-disappear-in-code-reviews/

- https://www.faros.ai/blog/ai-software-engineering
  - Draws on telemetry from over 10,000 developers across 1,255 teams,
  - Developers on teams with high AI adoption complete 21% more tasks and merge 98% more pull requests, but PR review time increases 91%, revealing a critical bottleneck: human approval.

https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/

- AI slows down developers (study uses open-source developer familiar with their code bases working on small tasks)

https://www.cerbos.dev/blog/productivity-paradox-of-ai-coding-assistants#dopamine-vs.-reality

- "The bottlenecks are not typing speed. They are design reviews, PR queues, test failures, context switching, and waiting on deployments."
- "you’re just trading less typing for more time reading and untangling code"
- "I loved Addy Osmani’s piece in Pragmatic Engineer because it nailed what many developers see. AI can get you 70% of the way, but the last 30% is the hard part. The assistant scaffolds a feature, but production readiness means edge cases, architecture fixes, tests, and cleanup:"

https://www.reddit.com/r/ExperiencedDevs/comments/1on84au/ai_wont_make_coding_obsolete_coding_isnt_the_hard/

- "Most of the difficulty lies in the problem itself, not in the tools. The hard part is the essential complexity of the requirements, not the accidental complexity of languages, frameworks, or build chains."
- "Coding is the boring/easy part. Typing is just transcribing decisions into a machine. The real work is upstream: understanding what’s needed, resolving ambiguity, negotiating tradeoffs, and designing coherent systems. By the time you’re writing code, most of the engineering is (or should be) already done."

## My On Personal Experience

Productivity Speedups

- Google replacement: "How do I do X with technology Y?"
- Code Base Exploration: "Implement feature X" then use the results to explore the code base
- Can Sometimes Solve Tickets

Productivity Slowdowns

- Codebase complexity: AI struggles with larger codebases and tangled logic
- Refactoring: AI-Generated code usually needs refactoring
- Author Code Review: developer needs to understand the code before a PR or code review
- Complex/Long Requirements: time to write down the amount of instruction required takes longer than it takes to do it by hand
- Tons of Required Instructions: e.g. 100 compiler errors
- Tons of Edge Cases: need to build a mental model of the code to understand all of the edge cases and what needs to be done

Reasons I Avoid AI for X

- I don't trust the AI to understand the problem and its complexity/nuance/requirements
- I'm working on a critical component requiring perfection, and I anticipate AI + review to be too risky in terms of correctness
- I don't know the code well and reading + understanding it is the bulk of the work (not the required changes)
- I anticipate AI prompting + review to be on par or slower than manually writing the code myself
- There are too many helper functions to be aware of and I don't want to include them all with the prompt
