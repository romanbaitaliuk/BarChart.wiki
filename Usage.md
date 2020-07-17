## Chart Configuration

Declare `ChartConfiguration` class in your view for all chart modifications

`let config = ChartConfiguration()` 

## Chart data

`ChartDataEntry` class represents a single entry in the chart with x- and y-coordinate. Prepare an array of entries for adding to the chart.

`var entries: [ChartDataEntry] = []`

## Creating the View

```
BarChartView()
.modifying(\.config, value: self.config)
.modifying(\.config.data.entries, value: self.entries)
.frame(height: 300)
```