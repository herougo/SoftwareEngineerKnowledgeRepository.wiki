Code reference

- https://github.com/herougo/CSharpProjectExperimentation/tree/cace0366301c761e0bf7eab95b281f278ccead2c

### Goals With This Code

1) Decouple the logic from WebForms as much as possible.
2) `Utility.Core` should not know about WebForms or redirects?


### File Structure
```
Utility.Core -> main application code (should have no reference to WebForms at all)

Utility.WebForms -> place to put WebForms-specific code
- Core -> WebFormsPage, WebFormsPageContext, WebFormsUtils
- Features
  - PageLoadResult
- Pages
  - About
    - Boilerplate -> code that doesn't contain business logic and has a standardized structure throughout the code base (aka it shouldn't need to be read)
      - AboutPage.cs -> inherits WebFormsPage
      - AboutPageLoaderFactory.cs
    - PageLoaders
      - Common
      - Path <- every path (i.e. every possible page load flow, such as a particular action) has a page loader
        - AboutMainPageLoader.cs
    - AboutPageState.cs -> contains all state that will be managed and set with the page loader
WebFormsExperiment -> actual WebForms project
- ...
- About.aspx.cs -> inherits AboutPage
```


### Code Snippets

```csharp
public class WebFormsPage : System.Web.UI.Page
{
    private void StartPageLoad(object sender, EventArgs e)
    {

    }

    protected virtual PageLoadResult PageLoadImpl(WebFormsPageContext pageContext)
    {
        return new PageLoadResult();
    }

    private void EndPageLoad(object sender, EventArgs e, WebFormsPageContext context, PageLoadResult result)
    {
        var pageLoadResultProcessor = new PageLoadResultProcessor();
        pageLoadResultProcessor.Process(context, result);
    }

    protected void PageLoad(object sender, EventArgs e)
    {
        StartPageLoad(sender, e);
        WebFormsPageContext pageContext = WebFormsUtils.ExtractFullContext(this, sender, e);
        PageLoadResult result = PageLoadImpl(pageContext);
        EndPageLoad(sender, e, pageContext, result);
    }
}


public class PageLoadResultProcessor
{
    public void Process(WebFormsPageContext context, PageLoadResult result)
    {
        if (result.ShouldRedirect)
        {
            context.Response.Redirect(result.RedirectUrl);
        }
        // ...
    }
}


public class AboutPage : WebFormsPage
{
    public AboutPageState State = new AboutPageState();

    protected override PageLoadResult PageLoadImpl(WebFormsPageContext pageContext)
    {
        var pageState = State;

        var pageLoaderFactory = new AboutPageLoaderFactory();
        var pageLoader = pageLoaderFactory.Create(pageContext.Action);
        return pageLoader.Load(pageContext, pageState);
    }
}

public partial class About : AboutPage
{
    protected void Page_Load(object sender, EventArgs e)
    {
        PageLoad(sender, e);
    }
}
```

### Analysis

Note the following

1) We turn the unstructured flow of the WebForms Page_Load into the following abstraction.

    a) Extract a WebFormsPageContext from the page

    b) pass the singular context variable as an input to PageLoadImpl, which returns a PageLoadResult

    c) PageLoad takes this PageLoadResult and performs redirects, etc if necessary.

2) Code-behind code is very small (shouldn't contain more than what is provided).
3) Page state is kept and managed in a custom AboutPageState class.

Further Improvements

1) Rename `Utility.Core` -> `Website.Core`, `Utility.WebForms` -> `Website.WebForms`, etc.
2) PageLoaders follow the following flow.

    a) Extract non-webforms context from WebFormsPageContext (e.g. `ContextToApiInputConverter`)

    b) Pass that context as input to "public API" method from `Utility.Core` (Takes in an input and gives a "result" output)

    c) Pass output to converter which can create a PageLoadResult and update the AboutPageState (e.g. `ApiOutputProcessor`)

Open Questions

1) How do I extract the Redirect logic into something that is decoupled from WebForms?

Potential Issues

1) Because we use the context to pageresult flow, we can't access Response directly and iteratively send json back (e.g. send json, sleep for 1 second, send more json, etc).

    - Idea: provide a service that's injected into "public API" constructor

2) There's a fair amount of boilerplate (but it should be scalable now?).