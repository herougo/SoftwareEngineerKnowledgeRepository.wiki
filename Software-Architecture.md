### Clean Architecture (Uncle Bob)

- (optional) https://www.youtube.com/watch?v=o_TH-Y78tt4

An architecture for software where you have the following layers.

1) **Domain** (enterprise-level business rules): includes entities, enterprise-level exceptions, enums, value objects, events, etc
2) **Application** (application-specific business rules): use cases (commands, queries, event handlers)
3) **Interface Adapters**: includes controllers, presenters, gateways
4) **Frameworks and Drivers**: includes external interfaces, UI, DB, Web, devices

The point is that we have a single direction of dependency for the layers (i.e. 4 depends on 3, which depends on 2, which depends on 1). 2 never depends on something from 3 for example. 

To make use of a database in the application layer for example, you have interfaces which are implemented in layer #4. You pass those objects as arguments to functions, constructors, etc. This way, the DB is mockable.

Advantages of clean architecture:

- highly testable
- framework independent
- DB independent (database should be a detail/plugin)
- UI independent

The video mentioned above refers to an "interactor" object. What is an interactor exactly? I'm not sure, but it seems like a black box which receives input, processes entities using business rules, then returns an output.

**Model-View-Presenter Pattern**: have a presenter module between the model and view, which transforms the data into something usable by the view (e.g. converting objects to strings).

**Command** - a directive to a computer program to perform a specific task
**Query** - request for information


