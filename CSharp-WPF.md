## Unsorted Rough Notes

### WPF Navigation

MainWindow.xaml

```XML
<Grid.Resources>
    <DataTemplate DataType="{x:Type vms:MakeReservationViewModel}">
        <views:MakeReservationView />
    </DataTemplate>
    <DataTemplate DataType="{x:Type vms:ReservationListingViewModel}">
        <views:ReservationListingView />
    </DataTemplate>
</Grid.Resources>

<ContentControl Content="{Binding CurrentViewModel}" />
```

### WPF

By default, controls span the entire window. Use grid or Stack.

Expander

- Vertical layout container:
- Ensure the parent container (like a StackPanel, or the row in a Grid) allows vertical auto-sizing.

```
dotnet publish -c Release --self-contained -p:PublishSingleFile=true
# --self-contained (.Net comes with it)
# p:PublishSingleFile=true (guess what this does)
```

Anchoring
```
Width="auto"
Height="auto"
VerticalAlignment="Stretch"
HorizontalAlignment="Stretch"
```

Grid.Resources
ContentControl

Scrolling

DockPanel
- specify DockPanel.Dock="Top" (or Left, Right, or Bottom)
- useful for holy grail layouts and other layouts
- The order of children elements matters.

ToolBar
