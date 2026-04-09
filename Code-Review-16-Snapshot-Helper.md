We have a low budget for creating automated tests. I was thinking we could do the following.
- Have AI write test inputs for all API endpoints
- Write a generic, widely-used helper function which constructs multiple checks (3rd-party API calls, file system writes, db writes, etc) to use with the snapshot assertion
- Use that helper function basically everywhere
Is this a good approach?

## AI Response

### **2. Major risks**

1. **False confidence**

   * Snapshot tests will tell you *something changed*, but they **don’t know if the change is correct**.
   * AI-generated inputs may miss edge cases, leaving critical bugs untested.

2. **Overly generic helper**

   * A single helper trying to validate *everything* will be extremely brittle.
   * Different endpoints may require very different normalization of outputs (e.g., timestamps, IDs, environment-specific paths). If your helper doesn’t handle these well, snapshots will constantly fail or require manual updates.

3. **Maintenance nightmare**

   * If your app changes, updating a monolithic snapshot helper or hundreds of AI-generated tests can be overwhelming.
   * You may spend more time “fixing snapshot failures” than actually catching real regressions.

4. **Blind spots**

   * Some failures, like subtle data corruption, security flaws, or business rule violations, won’t be detected unless you have **assertions tailored to the logic**, not just snapshots.
