## Main Question

Suppose we had a massive monorepo with millions of lines of code. How should we store, retrieve, and update context for AI agents when they work on coding tasks?

## Follow-up Questions

1) [ ] Suppose we delegate the context gathering work of 1 agent to another sub-agent, which returns its findings back to the main agent. Is this a good approach?
2) [ ] How useful is Jaymin West's Mulch library?
3) [ ] How do we build a production-ready customer service bot and manage its context?
4) [ ] How should one do compaction effectively?

## Resources

### Resource 1: Anthropic Article - Effective Context Engineering for AI Agents

Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

Context engineering for long-horizon tasks

- Compaction
- Structured note-taking: writing to external storage (outside the context window)
- Sub-agents