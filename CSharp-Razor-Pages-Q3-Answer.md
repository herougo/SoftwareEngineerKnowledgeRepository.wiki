# Prompt

In Razor Pages, how does the URL path correspondence with the Pages folder structure work?

# Answer (ChatGPT)

By default, Razor Pages maps the **`Pages` folder directly to the URL path**. The mapping is intentionally simple: the directory structure becomes the URL structure.

Here's how it works.

## Basic mapping

Suppose your project contains:

```text
Pages/
│
├── Index.cshtml
├── About.cshtml
├── Contact.cshtml
│
├── Products/
│   ├── Index.cshtml
│   ├── Details.cshtml
│   └── Edit.cshtml
│
└── Admin/
    ├── Users/
    │   ├── Index.cshtml
    │   └── Edit.cshtml
    └── Settings.cshtml
```

The URLs are:

| File                              | URL                 |
| --------------------------------- | ------------------- |
| `/Pages/Index.cshtml`             | `/`                 |
| `/Pages/About.cshtml`             | `/About`            |
| `/Pages/Contact.cshtml`           | `/Contact`          |
| `/Pages/Products/Index.cshtml`    | `/Products`         |
| `/Pages/Products/Details.cshtml`  | `/Products/Details` |
| `/Pages/Products/Edit.cshtml`     | `/Products/Edit`    |
| `/Pages/Admin/Users/Index.cshtml` | `/Admin/Users`      |
| `/Pages/Admin/Users/Edit.cshtml`  | `/Admin/Users/Edit` |
| `/Pages/Admin/Settings.cshtml`    | `/Admin/Settings`   |

Notice that **`Index.cshtml` is omitted from the URL**.

---

## PageModel correspondence

Each page normally has a corresponding PageModel:

```text
Pages/
    Products/
        Edit.cshtml
        Edit.cshtml.cs
```

The `.cshtml.cs` file is **not** part of the URL. It simply contains the page's code-behind.

---

## Areas

If you use Areas, the mapping becomes:

```text
Areas/
    Admin/
        Pages/
            Index.cshtml
            Users/
                Edit.cshtml
```

URLs become:

```text
/Admin
/Admin/Users/Edit
```

The `Areas` directory itself does not appear in the URL.

---

## Route parameters

You can extend the URL by adding route templates to the page directive.

For example:

```razor
@page "{id:int}"
```

```
Pages/
    Products/
        Details.cshtml
```

matches

```
/Products/42
```

and your PageModel can access:

```csharp
public IActionResult OnGet(int id)
{
    ...
}
```

You can define more complex templates:

```razor
@page "{category}/{id:int}"
```

matching

```
/Products/Books/42
```

or optional parameters:

```razor
@page "{id?}"
```

---

## Changing the URL

The physical location and URL don't have to match.

Suppose the page is located here:

```text
Pages/
    Admin/
        UserManagement.cshtml
```

Normally it is

```
/Admin/UserManagement
```

You can instead write

```razor
@page "/Users"
```

Now the URL becomes

```
/Users
```

even though the file is still under `Pages/Admin`.

This lets you organize pages for developers without exposing that organization in the URL structure.

---

## Custom route conventions

For larger applications, you can change routing globally during startup:

```csharp
builder.Services.AddRazorPages(options =>
{
    options.Conventions.AddPageRoute(
        "/Products/Edit",
        "Inventory/EditProduct");
});
```

Now **both** URLs work:

```
/Products/Edit
/Inventory/EditProduct
```

You can also remove routes, add folders, or create entirely custom conventions.

---

## Why this design works well

The folder structure naturally becomes the application's navigation structure:

```
Pages/
    Customers/
        Index.cshtml
        Details.cshtml
        Edit.cshtml
        Orders/
            Index.cshtml
            Details.cshtml
```

corresponds almost exactly to

```
/Customers
/Customers/Details
/Customers/Edit
/Customers/Orders
/Customers/Orders/Details
```

This is one of the defining characteristics of Razor Pages: **routing is page-centric rather than controller-centric**. In contrast to MVC, where a controller can serve many unrelated URLs through action methods, each Razor Page typically owns a single URL (or a small set of route variants) and contains everything needed to render and process that page. This close correspondence between the file system and the URL hierarchy makes navigation and maintenance straightforward, especially in applications where each page represents a distinct piece of functionality.
