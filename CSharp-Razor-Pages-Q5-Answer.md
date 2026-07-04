# Prompt

How can you avoid using Razor Pages-specific attributes (e.g. asp-area) in "a" tags?

# Answer (ChatGPT)

In Razor Pages, the key idea is to **avoid leaking routing knowledge (like `asp-area`, `asp-page`, `asp-route-*`) into your markup** by moving link generation into a *single abstraction layer*.

Here are the main ways to do that.

---

## 1. Use URL generation in code instead of tag helpers

Instead of:

```html
<a asp-page="/Products/Details" asp-route-id="5">View</a>
```

Generate the URL in the page model:

```csharp
public class IndexModel : PageModel
{
    public string ProductDetailsUrl(int id)
        => Url.Page("/Products/Details", new { id });
}
```

Then in Razor:

```html
<a href="@Model.ProductDetailsUrl(5)">View</a>
```

Now your markup is completely free of Razor Pages-specific attributes.

---

## 2. Centralize link building in a helper/service

If links are reused across pages, avoid duplicating `Url.Page(...)`.

Create a small service:

```csharp
public interface IAppUrls
{
    string ProductDetails(int id);
}

public class AppUrls : IAppUrls
{
    private readonly LinkGenerator _linkGenerator;

    public AppUrls(LinkGenerator linkGenerator)
    {
        _linkGenerator = linkGenerator;
    }

    public string ProductDetails(int id)
        => _linkGenerator.GetPathByPage("/Products/Details", values: new { id });
}
```

Usage in Razor:

```html
<a href="@AppUrls.ProductDetails(5)">View</a>
```

Now your views are decoupled from Razor Pages routing entirely.

---

## 3. Use route names (optional abstraction layer)

You can define named routes in `Startup` / `Program` (more common in MVC, but still possible via conventions), then generate URLs via:

```csharp
Url.RouteUrl("ProductDetails", new { id = 5 });
```

This removes `asp-page`, but still keeps routing logic out of markup.

---

## 4. Use “link model objects” (clean architecture style)

Instead of thinking “render an anchor tag”, return a model:

```csharp
public class LinkModel
{
    public string Href { get; set; }
    public string Text { get; set; }
}
```

Page model:

```csharp
public LinkModel ProductLink(int id) => new()
{
    Href = Url.Page("/Products/Details", new { id }),
    Text = "View"
};
```

Razor:

```html
<a href="@Model.ProductLink(5).Href">@Model.ProductLink(5).Text</a>
```

This is especially useful when building reusable UI components.

---

## 5. When *not* to remove tag helpers

It’s worth noting that `asp-page` / `asp-route-*` are not “bad”—they are:

* compile-time safe
* refactor-friendly
* declarative

So the real question is usually:

> Do you want **declarative convenience (tag helpers)** or **full decoupling (URL abstraction)**?

Most Razor Pages apps keep tag helpers unless there is a strong architectural reason (shared UI libraries, strict separation, or custom rendering layers).

---

## Rule of thumb

* **Small app / simple pages** → keep `asp-page`
* **Shared UI components / reusable links / clean architecture UI layer** → use `Url.Page` or a link service
* **Highly decoupled frontend layer** → expose only `href` values, no Razor routing constructs

---

If you want, I can show a pattern where Razor Pages behaves more like a “backend-for-frontend” and *all links are generated in a single routing module* (this is common in larger .NET systems).
