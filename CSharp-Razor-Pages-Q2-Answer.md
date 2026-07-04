# Prompt

In Razor Pages, how do you add POST REST endpoints?

# Answer (ChatGPT)

Razor Pages **can** handle POST requests, but they are **not designed to expose REST endpoints**. They are designed around page requests, where each endpoint is associated with a `.cshtml` page.

There are several approaches, depending on what you want.

## Option 1: Handler methods (recommended for page-specific AJAX)

If the POST is related to a page, use a handler.

**Index.cshtml**

```html
<button id="save">Save</button>

<script>
fetch("/Products/Edit?handler=Save", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "RequestVerificationToken":
            document.querySelector("input[name='__RequestVerificationToken']").value
    },
    body: JSON.stringify({
        name: "Widget"
    })
});
</script>
```

**Index.cshtml.cs**

```csharp
public class EditModel : PageModel
{
    public class SaveRequest
    {
        public string Name { get; set; }
    }

    public IActionResult OnPostSave([FromBody] SaveRequest request)
    {
        // Save

        return new JsonResult(new
        {
            success = true
        });
    }
}
```

The URL is

```
POST /Products/Edit?handler=Save
```

---

## Option 2: Multiple POST endpoints

You can have multiple handlers.

```csharp
public IActionResult OnPostDelete(int id)
{
}

public IActionResult OnPostPublish(int id)
{
}

public IActionResult OnPostArchive(int id)
{
}
```

These map to

```
POST /Products/Edit?handler=Delete
POST /Products/Edit?handler=Publish
POST /Products/Edit?handler=Archive
```

---

## Option 3: The default POST

```csharp
public IActionResult OnPost()
{
}
```

Maps to

```
POST /Products/Edit
```

This is typically used for HTML form submission.

---

## Option 4: Use API Controllers (recommended for REST APIs)

If you're building an actual REST API, use controllers instead of Razor Pages.

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    [HttpPost]
    public IActionResult Create(CreateProductRequest request)
    {
        ...
    }

    [HttpPut("{id}")]
    public IActionResult Update(int id, UpdateProductRequest request)
    {
        ...
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        ...
    }
}
```

Endpoints become

```
POST   /api/products
PUT    /api/products/5
DELETE /api/products/5
```

This is much closer to REST conventions.

---

## Option 5: Minimal APIs (.NET 6+)

If you only need a few endpoints, Minimal APIs are often the simplest solution.

```csharp
app.MapPost("/api/products", (CreateProductRequest request) =>
{
    return Results.Ok();
});
```

---

## Which should you choose?

| Scenario                          | Recommendation           |
| --------------------------------- | ------------------------ |
| Form submission from a Razor Page | `OnPost()`               |
| AJAX request for a Razor Page     | `OnPostHandlerName()`    |
| Several page-specific actions     | Multiple handler methods |
| Public REST API                   | API Controllers          |
| Small internal API                | Minimal APIs             |

### Recommendation

If the POST operation exists **only to support a specific Razor Page**, use an `OnPost...` handler. The handler is part of the page's lifecycle and integrates naturally with model binding, validation, and anti-forgery protection.

If you're exposing endpoints intended to be consumed independently of any page (for example, by a mobile app, another service, or multiple front-end pages), don't try to make Razor Pages behave like a REST API. Instead, create API Controllers or Minimal APIs and keep the Razor Pages focused on rendering HTML. This separation tends to produce a cleaner architecture and makes the API easier to evolve independently of the UI.

# Follow-up Prompt

If I use controllers, will the server for the Razor Pages and Controllers be the same?

# Answer (ChatGPT)

Yes. In a typical ASP.NET Core application, **Razor Pages and Controllers run in the same web application and on the same server**. They share the same:

* Process
* HTTP server (typically Kestrel)
* Dependency Injection container
* Authentication and authorization
* Configuration
* Logging
* Database connections
* Session (if enabled)
* Middleware pipeline

For example:

```
Internet
    │
    ▼
+------------------------------+
| ASP.NET Core Application     |
|                              |
|  Middleware                  |
|      │                       |
|      ├── Razor Pages         |
|      │      /Orders/Edit     |
|      │      /Products/List   |
|      │
|      └── API Controllers     |
|             /api/orders      |
|             /api/products    |
|                              |
| Shared Services              |
| - DbContext                  |
| - Repositories               |
| - Business services          |
| - Authentication             |
+------------------------------+
```

A common architecture looks like this:

```
UI
├── Razor Pages
└── JavaScript (fetch)

        │

Business Services
├── OrderService
├── ProductService
└── ...

        │

Repositories
        │

Database
```

Both the Razor Pages and API controllers call the same business services. You should avoid duplicating business logic in the controllers or page models.

For example:

```csharp
public class ProductService
{
    public void Create(CreateProductDto dto)
    {
        // Business logic
    }
}
```

Razor Page:

```csharp
public class CreateModel : PageModel
{
    private readonly ProductService _service;

    public IActionResult OnPost(CreateProductDto dto)
    {
        _service.Create(dto);
        return RedirectToPage("Index");
    }
}
```

API Controller:

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    private readonly ProductService _service;

    [HttpPost]
    public IActionResult Create(CreateProductDto dto)
    {
        _service.Create(dto);
        return Ok();
    }
}
```

Both endpoints use the same `ProductService`, so there is only one implementation of the business logic.

### When would they be separate servers?

Only if you intentionally split them into separate applications, for example:

* **Frontend:** Razor Pages at `https://www.example.com`
* **Backend:** API at `https://api.example.com`

That architecture is common when the API also serves mobile apps or other clients, but it's not required. For many applications, hosting Razor Pages and API controllers together in the same ASP.NET Core application is simpler and works very well.

# Follow-up Prompt

You mentioned "The handler is part of the page's lifecycle and integrates naturally with model binding, validation, and anti-forgery protection." Please expand on this.

# Answer (ChatGPT)

When people say that an `OnPost...` handler is "part of the page lifecycle," they mean that it participates in all the infrastructure that Razor Pages provides for processing a request. As a result, you write less plumbing code than you would if you treated the request as a generic API endpoint.

Here's what that means in practice.

## 1. Model binding

Suppose your page edits a customer.

```csharp
public class EditModel : PageModel
{
    [BindProperty]
    public CustomerEditModel Customer { get; set; }

    public void OnGet(int id)
    {
        Customer = _service.Load(id);
    }

    public IActionResult OnPost()
    {
        if (!ModelState.IsValid)
            return Page();

        _service.Save(Customer);

        return RedirectToPage("Success");
    }
}
```

When the user submits the form:

```html
<form method="post">
    <input asp-for="Customer.Name" />
    <input asp-for="Customer.Email" />

    <button>Save</button>
</form>
```

ASP.NET Core automatically:

1. Reads the posted form.
2. Creates a `CustomerEditModel`.
3. Populates its properties.
4. Assigns it to `Customer`.
5. Calls `OnPost()`.

You don't manually read `Request.Form`.

---

## 2. Validation

Suppose your model is

```csharp
public class CustomerEditModel
{
    [Required]
    public string Name { get; set; }

    [EmailAddress]
    public string Email { get; set; }
}
```

Before `OnPost()` executes:

* Validation attributes are evaluated.
* Validation errors are added to `ModelState`.

Then you simply write

```csharp
if (!ModelState.IsValid)
{
    return Page();
}
```

Returning `Page()` re-renders the same page:

* User input is preserved.
* Validation messages appear automatically.
* Invalid fields remain highlighted.

This works nicely with Razor's tag helpers:

```html
<input asp-for="Customer.Email" />
<span asp-validation-for="Customer.Email"></span>
```

---

## 3. Anti-forgery protection

One of the biggest benefits is built-in protection against Cross-Site Request Forgery (CSRF).

Suppose your page contains

```html
<form method="post">
```

Razor automatically inserts a hidden field similar to

```html
<input
    type="hidden"
    name="__RequestVerificationToken"
    value="..."
/>
```

When the form is submitted:

* the browser sends the token
* Razor validates it
* only then is `OnPost()` executed

If the token is missing or invalid, the request is rejected before your handler runs.

You don't have to remember to add the protection yourself for standard Razor forms.

---

## 4. Page state

The GET and POST naturally work together.

```
GET /Customer/Edit/5
        │
        ▼
OnGet()
        │
        ▼
Page rendered

        │

POST /Customer/Edit/5
        │
        ▼
OnPost()
```

Both handlers operate on the same page model.

They usually share:

* bound properties
* helper methods
* injected services
* validation logic

This makes page-oriented workflows straightforward.

---

## 5. Returning the page

A very common pattern is

```csharp
public IActionResult OnPost()
{
    if (!ModelState.IsValid)
        return Page();

    ...
}
```

Returning `Page()`:

* redisplays the page
* preserves entered values
* preserves validation errors
* doesn't require rebuilding everything manually

That's exactly what users expect after a validation error.

---

## Contrast with an API controller

An API endpoint typically looks like

```csharp
[HttpPost]
public IActionResult Save(CustomerDto dto)
{
    ...
}
```

The framework still performs model binding and validation, but the assumptions are different:

* the client is usually JavaScript or another application
* the response is JSON rather than HTML
* there is no page to redisplay
* there are no validation message tag helpers
* anti-forgery protection is not enabled by default because REST APIs are often authenticated with bearer tokens rather than cookies

Instead of

```csharp
return Page();
```

you would return something like

```csharp
return BadRequest(ModelState);
```

or

```csharp
return ValidationProblem(ModelState);
```

The client (for example, JavaScript in the browser) is then responsible for displaying the errors.

## Why this matters

Razor Pages are optimized for **page-based interactions**:

* Display a form
* Submit the form
* Validate the input
* Redisplay the form if there are errors
* Redirect on success

The framework provides a cohesive workflow for this pattern.

API controllers are optimized for **resource-based interactions**:

* Receive data (often JSON)
* Execute business logic
* Return an HTTP status code and, optionally, JSON

Neither approach is inherently better. If your POST exists solely because a user is interacting with a Razor Page, an `OnPost...` handler leverages the page lifecycle and minimizes boilerplate. If the endpoint is intended to be consumed independently of any page—by JavaScript across multiple pages, a mobile app, or another service—an API controller or Minimal API is usually the more appropriate choice.
