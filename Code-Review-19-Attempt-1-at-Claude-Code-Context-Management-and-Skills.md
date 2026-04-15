See the `.claude`, `ai/documentation`, `ai/plans`, and `ai/prompts` folders. Review the skills and context structure.

Challenges

1) Methodology for storing, naming, and retrieving plans is brittle and introduces cognitive load. Should probably be a command-line interface (e.g. `cmd-name get-task-plan next`).
2) This process is slow and should include the following.

    - A Ralph loop integration
    - Code review/validation steps