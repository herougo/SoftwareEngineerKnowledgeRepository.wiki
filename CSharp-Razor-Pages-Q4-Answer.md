# Prompt

In Razor Pages, how can you write reusable subcomponents for a page?

# Answer (ChatGPT)

In Razor Pages (ASP.NET Core), you don’t have “components” in the same built-in sense as Blazor, but you *do* have several good ways to build reusable subcomponents. The right choice depends on how much logic and reuse you need.

Here are the main options, from simplest to most powerful:

---

## 1. Partial Views (most common for UI fragments)

A **partial view** is a reusable `.cshtml` file you can embed inside pages or other partials.

### Example

**_Address.cshtml**

```html
@model AddressModel

<div>
    <div>@Model.Street</div>
    <div>@Model.City, @Model.PostalCode</div>
</div>
```

### Use it in a Razor Page:

```html
<partial name="_Address" model="Model.Address" />
```

### When to use:

* Simple UI fragments
* Reused markup with light or no logic
* Form sections, cards, small widgets

### Limitation:

* No built-in way to inject services or run complex logic (without hacks)

---

## 2. View Components (best for “mini MVC components”)

A **View Component** is like a lightweight controller + partial view. This is the closest thing to a true “reusable UI component” in Razor Pages.

### Example

**C# class**

```csharp
public class LatestOrdersViewComponent : ViewComponent
{
    private readonly IOrderService _orders;

    public LatestOrdersViewComponent(IOrderService orders)
    {
        _orders = orders;
    }

    public async Task<IViewComponentResult> InvokeAsync(int count)
    {
        var model = await _orders.GetLatest(count);
        return View(model);
    }
}
```

**View**

```
Views/Shared/Components/LatestOrders/Default.cshtml
```

```html
@model List<Order>

<ul>
@foreach (var order in Model)
{
    <li>@order.Id - @order.Total</li>
}
</ul>
```

### Use it in a Razor Page:

```csharp
@await Component.InvokeAsync("LatestOrders", new { count = 5 })
```

### When to use:

* Needs services (DB, APIs, etc.)
* Has logic or data fetching
* Reusable widgets (dashboards, menus, summaries)

---

## 3. Tag Helpers (best for reusable HTML syntax)

**Tag Helpers** let you create custom HTML-like elements.

### Example:

```html
<user-avatar user-id="123" />
```

This maps to a C# class:

```csharp
[HtmlTargetElement("user-avatar")]
public class UserAvatarTagHelper : TagHelper
{
    public int UserId { get; set; }

    public override void Process(TagHelperContext context, TagHelperOutput output)
    {
        output.TagName = "img";
        output.Attributes.SetAttribute("src", $"/avatars/{UserId}.png");
    }
}
```

### When to use:

* You want clean, declarative HTML
* You are creating reusable UI primitives (buttons, inputs, badges)
* You want behavior embedded in markup syntax

---

## 4. Partial Pages + Layout Sections (for structural reuse)

Razor Pages also supports:

### Layouts (`_Layout.cshtml`)

Used for global structure (header, footer, navigation).

### Sections

```html
@section Scripts {
    <script src="..."></script>
}
```

### When to use:

* Page structure, not components
* Shared scripts/styles or layout regions

---

## 5. Razor Class Libraries (for cross-project reuse)

If you want components reusable across multiple apps:

* Put partials, view components, and tag helpers into a **Razor Class Library (RCL)**

This is how you build shared UI packages.

---

## Quick decision guide

* **Partial View** → simple reusable HTML chunk
* **View Component** → reusable UI + logic/data access
* **Tag Helper** → reusable HTML-like syntax / UI primitives
* **RCL** → share components across multiple projects

---

## Practical recommendation

In most Razor Pages applications:

* Start with **partial views**
* Move to **view components** once you need logic or services
* Add **tag helpers** only when you want very clean markup APIs

---

If you want, I can show how to structure a real “component library” inside a Razor Pages app (folder layout + naming conventions + when to refactor from partial → component).
