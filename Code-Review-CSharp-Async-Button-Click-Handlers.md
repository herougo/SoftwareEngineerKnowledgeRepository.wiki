See the 2 methods that block the UI thread (no Task.Run) and the 2 methods that don't (Task.Run).

```C#
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private async void Button_Click(object sender, RoutedEventArgs e)
    {
        // Not Responsive!
        await Task.Delay(1);
        tbLog.Text += "Hi\n";
        Thread.Sleep(3000);
    }

    private async Task AsyncMethod()
    {
        await Task.Delay(1);
        tbLog.Text += "Hi\n";
        Thread.Sleep(3000);
        throw new Exception("hi");
    }

    private void Button_Click_1(object sender, RoutedEventArgs e)
    {
        // Not Responsive!
        try
        {
            _ = AsyncMethod();
        }
        catch (Exception ex)
        {
            tbLog.Text += "Exception: " + ex.ToString() + "\n";
        }
    }

    private async Task AsyncMethod2()
    {
        try
        {
            tbLog.Text += "Hi\n"; // 
            await Task.Run(() =>
            {
                Thread.Sleep(3000);
                Dispatcher.Invoke(() => tbLog.Text += "Done\n");
            });
        }
        catch (Exception ex)
        {
            tbLog.Text += "Exception: " + ex.ToString() + "\n";
        }
    }

    private void Button_Click_2(object sender, RoutedEventArgs e)
    {
        // Responsive
        _ = AsyncMethod2();
    }

    private async void Button_Click_3(object sender, RoutedEventArgs e)
    {
        // Responsive
        tbLog.Text += "Hi\n";

        await Task.Run(() =>
        {
            Thread.Sleep(3000);
        });
    }
}
```