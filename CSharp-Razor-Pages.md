## Start

https://learn.microsoft.com/en-us/aspnet/core/tutorials/razor-pages/?view=aspnetcore-10.0

A good resource to start (warning: the popup ads are very annoying):

- https://www.learnrazorpages.com/razor-pages/tutorial/bakery7

## Questions (Answers Based on ChatGPT Answers)

### 1) What are the steps the server takes when rendering a page?

(include page model constructor, `_Layout.cshtml`, `_ViewStart.cshtml`, `_ViewImports.cshtml`)

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q1-Answer)

### 2) How do you add POST REST endpoints?

(Missing) [Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q2-Answer)

### 3) How does the URL path correspondence with the Pages folder structure work?

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q3-Answer)

### 4) How can you write reusable subcomponents for a page?

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q4-Answer)

### 5) How can you avoid using Razor Pages-specific attributes (e.g. asp-area) in a tags?

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q5-Answer)

### 6) Suppose I want to write my application so that it is maximally decoupled from the Razor Pages technology so that a migration to a new technology in 10 years is easy. What guidelines should I follow?

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q6-Answer)

### 7) What is OnPost used for in Razor Pages?

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q7-Answer)

### 8) How does Razor Pages know to look in wwwroot for js and css files?

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q8-Answer)

### 9) Is it a good idea to extract all of a page's state into its own class?

```csharp
public class PrivacyPageState
{
    public int Id { get; set; }

    public void Setup()
    {
        Id = 1;
    }
}


public class PrivacyModel : PageModel
{
    public PrivacyPageState State { get; } // contains all state for the PrivacyPage accessible through properties

    private readonly ILogger<PrivacyModel> _logger;

    public PrivacyModel(ILogger<PrivacyModel> logger)
    {
        State = new PrivacyPageState();

        _logger = logger;
    }

    public void OnGet()
    {
        State.Setup(); // prepares the state for Razor Page

        // ...
    }
}
```

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q9-Answer)

### 10) How can I use different layouts based on the URL path?

[Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/CSharp-Razor-Pages-Q10-Answer)
