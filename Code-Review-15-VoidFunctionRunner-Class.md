Consider the following rough code.

```csharp
public abstract class VoidFunctionRunnerFactory<T> where T : VoidFunctionRunner
{
    
}

public abstract class VoidFunctionRunner
{
    protected _done = false;

    public abstract bool RunImpl();

    public bool Run()
    {
        if (_done) throw Exception("Run cannot be called twice");

        try
        {
            RunImpl();
        }
        catch (Exception ex)
        {
            throw;
        }
        finally
        {
            _done = true;
        }
    }
}
```
We use it like this.
```csharp
public PdfToTiffFnArgs
{
    ...
}

public PdfToTiffFnDependencies
{
    ...
}

public class PdfToTiffFn
{
    public PdfToTiffFn(...) { ... }

    public override RunImpl() { ... }

    public byte[] GetOutput()
    {
        ...
    }

    private void Helper1(..) { ... }
}

public class PdfToTiffFnFactory : VoidFunctionRunnerFactory<PdfToTiffFn>
{
    public PdfToTiffFnFactory(Dependency1 dep1)
    {
        ...
    }


    public PdfToTiffFn Create(PdfToTiffFnArgs arguments)
    {
        return new PdfToTiffFn(dependencies, arguments);
    }
}
```
Why do this? The point is that we can take 1 giant method and break logic down into smaller private sub-methods. When you look at a function runner class, you can be sure that it's self-contained and does "1 thing".

TODO: review this approach.

Personal Thoughts

- What's wrong with having a PdfToTiffService and making most methods private? As you implemented it, it doesn't prevent anyone from adding many public methods.
