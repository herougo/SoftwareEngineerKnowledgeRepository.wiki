Question: How can we migrate a code base using a massive amount of static methods?

## Resource 1: What should I do to convert static class/methods to a more SOLID and decoupled architecture?

source: https://www.reddit.com/r/csharp/comments/vnjjti/what_should_i_do_to_convert_static_classmethods/

LondonPilot recommends the following.


If you have:

 
```csharp
public static class Demo
{
    public static void DoStuff() { }
}
```

Then I would write:

```csharp
public interface IDemoWrapper
{
    void DoStuff();
}

public class DemoWrapper : IDemoWrapper
{
    public void DoStuff()
    {
        Demo.DoStuff();
    }
}

services.AddScoped<IDemoWrapper, DemoWrapper>();
```

An alternative is to directly change the DemoWrapper into a non-static class, but that requires many changes at once.

My comment:

- What if there is a circular dependency of static methods (i.e. class A method calls class B method, which calls a method in class A)?


## Resource 2: Untangling code that depends on static class/methods to use dependency injection?

source: https://www.reddit.com/r/csharp/comments/10dphpp/untangling_code_that_depends_on_static/

(skipped)

## Resource 3: ChatGPT

Prompt: List 3 ways to migrate a static class to a C# dependency injection-based service.

### 1) Static Facade → Instance Service (Transitional Wrapper)

Idea:

Keep the static API, but move the real logic into an instance service resolved from DI.

How it works

```csharp
// New service
public interface IOrderCalculator
{
    decimal CalculateTotal(Order order);
}

public class OrderCalculator : IOrderCalculator
{
    public decimal CalculateTotal(Order order) => ...
}

// Legacy static facade
public static class OrderCalculatorStatic
{
    public static decimal CalculateTotal(Order order)
    {
        return ServiceLocator.Get<IOrderCalculator>()
                             .CalculateTotal(order);
    }
}
```
### 2) Constructor Injection + Gradual Call-Site Refactor

Idea:
Convert the static class into a normal service and update consumers progressively.

Before

```csharp
public static class EmailSender
{
    public static void Send(string to, string body) { ... }
}
```

After

```csharp
public interface IEmailSender
{
    void Send(string to, string body);
}

public class EmailSender : IEmailSender
{
    public void Send(string to, string body) { ... }
}
```

Consumer migration

```csharp
public class OrderService
{
    private readonly IEmailSender _emailSender;

    public OrderService(IEmailSender emailSender)
    {
        _emailSender = emailSender;
    }
}
```

### 3) Extract Stateless Logic + Inject Infrastructure Dependencies

Idea:
Split the static class into:

Pure logic (static or instance, no dependencies)

DI-managed infrastructure (I/O, DB, config, time, logging)

Before

```csharp
public static class TokenGenerator
{
    public static string Generate()
    {
        return DateTime.UtcNow + Configuration.Secret;
    }
}
```

After

```csharp
public class TokenGenerator
{
    private readonly IClock _clock;
    private readonly ISecrets _secrets;

    public TokenGenerator(IClock clock, ISecrets secrets)
    {
        _clock = clock;
        _secrets = secrets;
    }

    public string Generate()
    {
        return _clock.UtcNow + _secrets.Secret;
    }
}
```

## Resource 4: ChatGPT

May need to use a temporary adapter

```csharp
public static class LegacyAdapter {
    public static IMyService Instance { get; set; }
    public static void DoWork() => Instance.DoWork();
}
```

Register Instance from DI at startup. Gradually remove the adapter when callers are migrated.