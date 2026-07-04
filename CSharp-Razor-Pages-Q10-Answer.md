# Prompt

In Razor Pages, how can I use different layouts based on the URL path?

# Answer (ChatGPT)

In Razor Pages you can switch layouts based on the URL, but you don’t typically “read the URL” directly in Razor—you use conventions that *map URL structure → layout choice*.

Here are the main approaches, from simplest to most flexible.

---

## 1) Use `_ViewStart.cshtml` with conditional logic (most common)

`_ViewStart.cshtml` runs before every Razor Page view is rendered, so it’s the natural place to choose a layout.

You can branch based on the request path:

```cshtml
@{
    var path = Context.Request.Path.Value ?? "";

    if (path.StartsWith("/Admin"))
    {
        Layout = "_AdminLayout";
    }
    else if (path.StartsWith("/Account"))
    {
        Layout = "_AuthLayout";
    }
    else
    {
        Layout = "_Layout";
    }
}
```

### Why this works well

* Centralized
* No duplication in pages
* Easy to extend by URL prefix

---

## 2) Use folder-based `_ViewStart.cshtml` (cleaner architecture)

Razor Pages supports *hierarchical `_ViewStart.cshtml` files*, meaning you can scope layouts by folder instead of inspecting URLs.

Example structure:

```
/Pages
  /_ViewStart.cshtml        (default layout)
/Pages/Admin
  /_ViewStart.cshtml        (admin layout)
/Pages/Account
  /_ViewStart.cshtml        (auth layout)
```

### `/Pages/_ViewStart.cshtml`

```cshtml
@{
    Layout = "_Layout";
}
```

### `/Pages/Admin/_ViewStart.cshtml`

```cshtml
@{
    Layout = "_AdminLayout";
}
```

### Why this is usually preferred

* No runtime URL parsing
* Matches Razor Pages routing model (folder = URL)
* Easier to maintain long-term

---

## 3) Set layout per page in `PageModel`

You can assign layout explicitly from code:

```csharp
public class PrivacyModel : PageModel
{
    public void OnGet()
    {
        ViewData["Layout"] = "_AdminLayout";
    }
}
```

Then in `_ViewStart.cshtml`:

```cshtml
@{
    Layout = ViewData["Layout"] as string ?? "_Layout";
}
```

### Use this when:

* Layout depends on runtime data (user role, feature flags, etc.)
* Not just URL structure

---

## 4) Use a Razor Page convention (advanced, powerful)

You can centralize logic in `Program.cs`:

```csharp
services.AddRazorPages()
    .AddRazorPagesOptions(options =>
    {
        options.Conventions.AddFolderApplicationModelConvention("/Admin", model =>
        {
            model.Filters.Add(new LayoutFilter("_AdminLayout"));
        });
    });
```

Then implement a simple filter:

```csharp
public class LayoutFilter : IPageFilter
{
    private readonly string _layout;

    public LayoutFilter(string layout)
    {
        _layout = layout;
    }

    public void OnPageHandlerExecuting(PageHandlerExecutingContext context)
    {
        context.HttpContext.Items["Layout"] = _layout;
    }

    // no-op
    public void OnPageHandlerExecuted(PageHandlerExecutedContext context) { }
    public void OnPageHandlerSelected(PageHandlerSelectedContext context) { }
}
```

(Usually people still combine this with `_ViewStart` reading from `HttpContext.Items`.)

---

## Recommended approach

In most Razor Pages apps:

* **Best default:** folder-based `_ViewStart.cshtml`
* **Best fallback:** root `_ViewStart.cshtml` with `StartsWith("/Admin")`
* **Best dynamic control:** set via `ViewData` or `HttpContext.Items`

---

## Rule of thumb

If the decision is based on **URL structure**, prefer:

> Folder-based `_ViewStart.cshtml`

If it’s based on **runtime state**, prefer:

> ViewData / HttpContext.Items / filters

---

If you want, I can also show how to do this cleanly when you’re trying to *decouple Razor Pages entirely* (so layouts aren’t tied to routing conventions).
