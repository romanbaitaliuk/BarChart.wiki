## Chart Configuration

Declare `ChartConfiguration` class in your view for all chart modifications.

`let config = ChartConfiguration()` 

## Chart data

`ChartDataEntry` class represents a single entry in the chart with x- and y-coordinate. Prepare an array of entries for adding to the chart.

`var entries: [ChartDataEntry] = []`

You can use `@State` on this property to reactively update your chart. Alternatively, you can apply new entries directly to the config.

`self.config.data.entries = newEntries`

## Creating the View

```
BarChartView()
.modifying(\.config, value: self.config)
.modifying(\.config.data.entries, value: self.entries)
.frame(height: 300)
```

*Note `frame` is a default SwiftUI view modifier.*