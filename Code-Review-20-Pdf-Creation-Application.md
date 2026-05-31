README Source: https://github.com/herougo/ExperimentationMonoRepo/tree/main/csharp_projects/PlannerCreator

# PlannerCreator

This is not actually a Planner Creator. I created this repo for the purpose of trying out the iText library with simple example. I used dependency injection and organized the files in a particular way to attempt to "make the application scalable".

## Lessons Learned

1) The Dependency Injection way of doing things has a lot of boilerplate!
2) Naming DI extension methods can be annoying.
3) I should not put Pdf services and interfaces in the same PDF project (either Utility should depend on the pdf project or the other way around). Interfaces should be low in the dependency system.
4) I should do the PDF implementation as a separate infrastructure project, with interfaces elsewhere in the dependency tree.
5) I should maybe do vertical slice architecture with tests which verify proper dependency references (i.e. no domain depending on infrastructure).

