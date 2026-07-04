# Prompt

Suppose I want to write my application so that it is maximally decoupled from the Razor Pages technology so that a migration to a new technology in 10 years is easy. What guidelines should I follow?

# Answer (ChatGPT)

If your goal is “swap Razor Pages out in 10 years with minimal pain,” the key idea is: **Razor Pages should be a thin delivery layer only**, and everything meaningful should live outside it.

Here are practical guidelines that work well in real ASP.NET Core systems.

---

## 1. Treat Razor Pages as a “UI adapter layer”

Your Razor Pages code (PageModels, handlers, views) should only do things like:

* accept input (query string, form posts)
* call application services
* return a view / redirect / status code
* map results into view models

**Rule of thumb:**
If you can’t imagine rewriting it in another UI framework in a day or two, it probably doesn’t belong in Razor Pages.

---

## 2. Put business logic in an Application layer (not PageModels)

Create a separate layer like:

* `Application` (use cases)
* `Domain` (business rules)
* `Infrastructure` (DB, email, file system, APIs)

Example structure:

```
/Domain
/Application
/Infrastructure
/Web (Razor Pages)
```

Razor Pages depends inward only:

```
Web → Application → Domain
         ↓
    Infrastructure (via interfaces)
```

---

## 3. Model everything as use cases (not pages)

Instead of thinking:

> “This Razor Page does X”

Think:

> “This use case does X”

Example:

* `CreateOrder`
* `GetOrderDetails`
* `CancelOrder`

Each becomes an application service:

```csharp
public interface ICreateOrderUseCase
{
    Task<CreateOrderResult> Execute(CreateOrderCommand command);
}
```

Razor Page just calls it.

---

## 4. Never let EF Core or external libraries leak into UI

Avoid:

* `DbContext` in PageModels
* EF entities in Razor views
* HTTP clients in PageModels
* direct file system calls in Web layer

Instead:

* inject interfaces like `IOrderRepository`, `IEmailSender`
* implement them in Infrastructure

---

## 5. Use DTOs or ViewModels between layers

Do NOT pass domain entities directly to Razor Pages.

Use:

* `Command` objects (input)
* `Result / DTO` objects (output)
* `ViewModel` objects (UI shape)

This prevents UI coupling to your domain model structure.

---

## 6. Keep Razor PageModels “dumb”

A good PageModel should look like:

```csharp
public class CreateModel : PageModel
{
    private readonly ICreateOrderUseCase _useCase;

    public CreateModel(ICreateOrderUseCase useCase)
    {
        _useCase = useCase;
    }

    public async Task<IActionResult> OnPostAsync(CreateOrderInput input)
    {
        var result = await _useCase.Execute(input.ToCommand());

        if (!result.Success)
            return Page();

        return RedirectToPage("Success");
    }
}
```

No business rules. No persistence logic. No orchestration complexity.

---

## 7. Avoid Razor-specific concepts leaking outward

Try not to let these concepts escape Web layer:

* `ModelState`
* `IFormFile`
* `HttpContext`
* `RedirectToPage`
* `PageModel`
* routing attributes

If needed, translate them at the boundary.

---

## 8. Isolate external dependencies behind interfaces

Anything that might change in 10 years:

* email providers
* payment systems
* storage
* logging frameworks
* messaging queues

Wrap them:

```csharp
public interface IEmailSender
{
    Task SendAsync(EmailMessage message);
}
```

---

## 9. Avoid “UI-driven domain design”

A common trap:

> “We built the domain model based on how Razor Pages needed to display it.”

Instead:

* domain should reflect business concepts
* UI adapts to domain, not the reverse

---

## 10. Be careful with Razor Page conventions as architecture

Razor Pages encourages:

* page-centric structure
* implicit routing via file structure
* handler methods (`OnGet`, `OnPost`)

These are fine—but don’t let them define your architecture.

Think of them as:

> “entry points into your application layer”

not the architecture itself.

---

## 11. Prefer explicit dependencies over framework magic

Avoid hidden coupling like:

* static service locators
* heavy use of `[BindProperty]` everywhere
* injecting `IServiceProvider` and resolving dynamically

Prefer explicit constructors and interfaces.

---

## 12. Write integration tests at the Application layer

To support future migration:

* test use cases independently of Razor Pages
* treat Razor Pages as thin and mostly untested or lightly tested
* ensure business logic is UI-agnostic

This is what makes migration realistic later.

---

## Mental model that helps most

If you were to replace Razor Pages with something else:

* MVC controllers? minimal change
* Blazor? mostly UI rewrite
* React frontend + API? mostly add API layer
* desktop app? reuse Application layer directly

If that isn’t true, the coupling is too high.

---

## Bottom line

To maximize future portability:

> **Razor Pages should be disposable. Your Application layer should be permanent.**

If you want, I can show a concrete “Razor Pages vs Clean Architecture folder structure” or a full example flow (UI → use case → domain → DB) to make this more tangible.
