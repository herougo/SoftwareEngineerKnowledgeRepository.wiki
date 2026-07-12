# Prompt

Review this proof-of-concept C# code for organizing an async background worker for use in WPF.


```csharp
public interface ICustomProgress<T>
{
    void ReportProgress(T outputFromWork);
}

public interface IWorkDoer<T>
{
    bool IsDone { get; }
    bool IsSuccess { get; }

    T DoWork();

    void OnSuccessfulCompletion();

    void OnUnsuccessfulCompletion();

    void OnCancellation(OperationCanceledException e);

    void OnUnhandledException(Exception ex);

    void OverrideDoneAndSuccess(bool isDone, bool isSuccess);
}

public class WorkDelegator<T>
{
    private readonly IWorkDoer<T> _workDoer;
    private readonly ICustomProgress<T> _progress;

    public WorkDelegator(IWorkDoer<T> workDoer, ICustomProgress<T> progress)
    {
        _workDoer = workDoer;
        _progress = progress;
    }

    public async Task RunAsync(CancellationToken ct)
    {
        try
        {
            while (!_workDoer.IsDone)
            {
                ct.ThrowIfCancellationRequested();
                T output = await Task.Run(() => _workDoer.DoWork(), ct);
                if (_workDoer.IsDone && !_workDoer.IsSuccess)
                {
                    break;
                }
                _progress.ReportProgress(output);
            }

            if (_workDoer.IsSuccess)
            {
                _workDoer.OnSuccessfulCompletion();
            }
            else
            {
                _workDoer.OnUnsuccessfulCompletion();
            }
        }
        catch (OperationCanceledException e)
        {
            _workDoer.OverrideDoneAndSuccess(false, false);
            _workDoer.OnCancellation(e);
        }
        catch (Exception ex)
        {
            _workDoer.OverrideDoneAndSuccess(false, false);
            _workDoer.OnUnhandledException(ex);
        }
    }
}

public class ProjectLoaderBackgroundWorkerContext
{
    public ProjectLoaderBackgroundWorkerContext() { }
}

public class ProjectLoaderCustomProgress : ICustomProgress<ProjectLoaderWorkOutput>
{
    private readonly IProgress<ProjectLoaderWorkOutput> _progress;

    public ProjectLoaderCustomProgress(
        IProgress<ProjectLoaderWorkOutput> progress
    )
    {
        _progress = progress;
    }

    public void ReportProgress(ProjectLoaderWorkOutput outputFromWork)
    {
        _progress.Report(outputFromWork);
    }
}

public class ProjectLoaderWorkDoer : IWorkDoer<ProjectLoaderWorkOutput>
{
    public bool IsDone { get; private set; } = false;
    public bool IsSuccess { get; private set; } = false;

    private readonly ProjectLoaderBackgroundWorkerContext _mainThreadContext;

    public ProjectLoaderWorkDoer(
        ProjectLoaderBackgroundWorkerContext mainThreadContext)
    {
        _mainThreadContext = mainThreadContext;
    }

    public ProjectLoaderWorkOutput DoWork()
    {
        Thread.Sleep(3000);
        IsDone = true;
        IsSuccess = true;
        return new ProjectLoaderWorkOutput()
        {
            PercentCompleted = 100,
            Message = "Done"
        };
    }

    public void OnSuccessfulCompletion()
    {
        Console.WriteLine("Successful completion!");
    }

    public void OnUnsuccessfulCompletion()
    {
        Console.WriteLine("Unsuccessful completion!");
    }

    public void OnCancellation(OperationCanceledException e)
    {
        Console.WriteLine("Cancelled");
    }

    public void OnUnhandledException(Exception ex)
    {
        Console.WriteLine("Unhandled exception: " + ex.Message);
    }

    public void OverrideDoneAndSuccess(bool isDone, bool isSuccess)
    {
        IsDone = isDone;
        IsSuccess = isSuccess;
    }
}

public class ProjectLoaderWorkOutput
{
    public int PercentCompleted { get; set; } = 0;

    public string Message { get; set; } = string.Empty;
}

internal class Program
{
    static async Task Main(string[] args)
    {
        CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();

        IProgress<ProjectLoaderWorkOutput> progress = 
            new Progress<ProjectLoaderWorkOutput>(MyProgress);
        ICustomProgress<ProjectLoaderWorkOutput> customProgress =
            new ProjectLoaderCustomProgress(progress);
        ProjectLoaderBackgroundWorkerContext backgroundThreadContext = new ProjectLoaderBackgroundWorkerContext();

        IWorkDoer<ProjectLoaderWorkOutput> workDoer
            = new ProjectLoaderWorkDoer(backgroundThreadContext);

        WorkDelegator<ProjectLoaderWorkOutput> delegator = new WorkDelegator<ProjectLoaderWorkOutput>(workDoer, customProgress);

        await delegator.RunAsync(cancellationTokenSource.Token);

    }

    private static void MyProgress(ProjectLoaderWorkOutput outputFromWork)
    {
        Console.WriteLine(outputFromWork.PercentCompleted + "%: " + outputFromWork.PercentCompleted);
    }
}
```

# ChatGPT Answer

[ChatGPT Answer](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-22-Handling-Background-Work-with-Progress-ChatGPT-Answer)

# Updated Prompt