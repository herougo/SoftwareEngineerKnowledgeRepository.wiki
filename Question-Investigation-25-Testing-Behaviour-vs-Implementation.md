## Questions

1) What does it mean to test behaviour vs implementation?
2) Should you test behaviour or implementation?

## Notes

### Medium Article by Victor Ronin

Source: https://medium.com/@victor.ronin/should-you-test-only-expected-software-behaviors-vs-implementation-details-6a925c510f7b

This article is a response to a talk from Ian Cooper. Here's a brief summary.

- Unit tests (produced in TDD style) too often concentrate on testing classes. They should be targeting module public interfaces/behavior of your software.
- Taking into account that you target implementation details (read: some internal classes), you couple your test code heavily to the implementation.
- The above problems result in a higher cost of refactoring because each time you do even minor refactoring, you have to fix tests.

And his recommendation is to test only behavior/module public API. If you had to write some tests around some (internal) functionality, you should delete it afterward.

Victor Ronin comments

- "Tests help to explain how to use some specific piece of code. ... even after the original engineer has long left the company"
- "Yes. I agree with the argument that tests are coupled to implementation, and it slows things down when you change the implementation."
- "However, I completely disagree with the approach. You are solving some mid-size annoyance by increasing the chance of quality going down."
- I think the true North Star is
    - How to have a high-quality product
    - How to be able to deliver new functionality (with high quality) fast
    - How to do these two things in the long term.

### My Personal Opinions

For small teams

- Focus on behaviour

For large teams

- behaviour and important implementation