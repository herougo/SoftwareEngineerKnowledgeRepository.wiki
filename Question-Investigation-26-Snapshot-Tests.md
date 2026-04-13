## Table of Contents

- Benefits
- Drawbacks
- Key use cases
- Key cases to avoid
- Snapshot best practices
- General Test Best Practices

## Benefits

- **Rapid Test Creation**: Snapshot tests are significantly faster to implement than traditional unit tests because they require only a single assertion (e.g., `toMatchSnapshot()`) rather than multiple explicit assertions for every property or DOM element.
- **Regression Prevention**: They effectively catch unintended changes in complex structures. If any part of the output changes, the test fails, alerting the developer to a potential regression.
- **Simplified Verification of Complex Data**: They are ideal for testing large serializable outputs like deeply nested JSON objects, HTML trees, or CloudFormation templates that would be tedious to assert manually.
- **Enhanced Code Reviews**: When committed to version control, snapshots provide a "paper trail." Reviewers can see exactly how a code change modified the UI or data structure through a clear text diff in the pull request.
- **Visual Documentation**: Stored snapshots act as living documentation, showing the intended state of a component across different configurations (e.g., loading, error, and success states). 

## Drawbacks

- **Sensitive to Change**: Using snapshots for frequently changing behaviour can lead to more work fixing tests, slowing development.
- **Scattered expected outputs**: Expected outputs aren't kept with the actual test, so reviewing snapshot-based tests can be more difficult.
- **Can become "approve without thinking"**: It is easy to regenerate the snapshots, so it is tempting to just do that and move on. However, this practice could let bugs into the application.
- **Poor at expressing intent**: For example, a line like `Assert.Equal(expected.Id, result.Id);` communicates intent better than snapshotting the entire object.
- **Version control noise**: Snapshot changes can bloat PRs and make merge conflicts annoying.

## Key Use Cases

- **UI Component Integrity**: Widely used in frameworks like React (via Jest) and SwiftUI to ensure visual consistency.
- **Refactoring Guardrails**: Provides confidence during large-scale code refactors by verifying that the final output remains identical even if the internal logic changed.
- **Infrastructure as Code (IaC)**: In tools like AWS CDK, they verify that generated infrastructure templates match the developer's intent.
- **Mobile Development**: Helps verify that layouts render correctly across various device sizes and orientations.
- **Localization Testing**: Quickly identifies UI "breakage" (e.g., text overflow or missing translations) when switching between different languages. 
- **API Responses**
- **Generated SQL**
- **Generated content (emails, reports)**

## Key Cases to Avoid

- You need to validate specific business rules
- Internal objects with irrelevant fields
- Test intent must be very clear
- You only care about a few fields

## Snapshot Best Practices

### Obvious Best Practices

- **Control non-determinism**: Dates, IDs, etc can change with different runs of the test, so they should be omitted from the snapshot comparison.
- **Use explicit serialization (JsonSerializer) instead of ToString**
- **Review diffs carefully (never auto-accept)**: It can be tempting to auto-accept snapshot updates, but this can let bugs into the application.
- **Account for JSON whitespace**: The test should not fail because the JSON gets formatted differently.
- **Keep snapshots in source control**

### Key Best Practices

1. **Snapshot stable, meaningful outputs**: Using snapshots for frequently changing behaviour can lead to more work fixing tests, slowing development. Furthermore, snapshots should test what's important instead of just everything.
2. **Keep snapshots small and focused**: Large snapshots become unreadable and get blindly approved.
3. **Be careful with overuse**
4. **Combine with behavioral assertions**: For example, include a line like `Assert.Equal(expected.Id, result.Id);` before the snapshot match to communicate intent.

## General Test Best Practices

1. **Test behavior, not implementation**: You generally want tests to answer: “What does the system do?”, not “How does it do it?”
    - Good:
        - Input → output
        - State changes
        - Observable side effects (DB writes, events, HTTP responses)
    - Be careful with:
        - Verifying internal method calls
        - Overusing mocks just to assert interactions
2. **Keep tests small and focused**: Each test should validate one thing.
    - One scenario per test
    - One reason to fail
    - Avoid “kitchen sink” tests
3. **Use clear AAA structure (Arrange–Act–Assert)**
4. **Separate unit vs integration tests**
    - Unit tests:
        - Fast (<10ms ideally)
        - No I/O
        - Fully isolated
    - Integration tests:
        - Real DB / API / filesystem
        - Validate wiring and configuration
5. **Name tests clearly**: e.g. `GetUser_ShouldReturnNull_WhenUserDoesNotExist`
6. **Keep tests fast**
7. **Test edge cases—but not obsessively**
8. **Make failures easy to debug**
    - Use clear assertions
    - Avoid overly abstract test helpers
    - Log useful context when tests fail