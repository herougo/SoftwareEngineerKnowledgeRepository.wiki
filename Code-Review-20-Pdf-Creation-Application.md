Source: https://github.com/herougo/ExperimentationMonoRepo/tree/main/csharp_projects/PlannerCreator

## README

```
# PlannerCreator

This is not actually a Planner Creator. I created this repo for the purpose of trying out the iText library with simple example. I used dependency injection and organized the files in a particular way to attempt to "make the application scalable".

## Lessons Learned

1) The Dependency Injection way of doing things has a lot of boilerplate!
2) Naming DI extension methods can be annoying.
3) I should not put Pdf services and interfaces in the same PDF project (either Utility should depend on the pdf project or the other way around). Interfaces should be low in the dependency system.
4) I should do the PDF implementation as a separate infrastructure project, with interfaces elsewhere in the dependency tree.
5) I should maybe do vertical slice architecture with tests which verify proper dependency references (i.e. no domain depending on infrastructure).
```

## Question: How do I deal with helper functions which depend on PdfDocument objects?

### Prompt

I'm building a C# application that builds PDFs with iText. I need a helper function that depends on the PdfDocument object. Should I pass that as an argument to the helper method? Or should I do something else like the following?

```csharp
public class CoverPageAdder {
    private readonly PdfDocument _document;

    public MyHelperClass(PdfDocument document) {
        _document = document;
    }

    public void AddCoverPage() {
        // add cover page to document
    }
}
```
### AI Response Highlights (ChatGPT)

1) **Complex PDF Generation** -> builder class
2) **Single Helper Method** -> stateless helper

```csharp
// 1
public interface IPdfBuilder
{
    void AddCoverPage();
    void AddSummary();
    void AddAppendix();
}

var builder = new PdfBuilder(document);
```

```csharp
// 2
public class CoverPageAdder : ICoverPageAdder
{
    public void AddCoverPage(PdfDocument document)
    {
        ...
    }
}
```

## Question: What about creating a context variable (with the PdfWriter, PdfDocument, etc) that keeps all context variables in one DTO object?

My opinion: There might be many different context variables that are needed to make this work. At the end of the day, I think it makes sense to start with individual arguments (all context variables first followed by all config variables), then create grouped DTOs if necessary.

