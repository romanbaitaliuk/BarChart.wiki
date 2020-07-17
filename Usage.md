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

## Styling chart

### Background colour

You can set background colour by using default SwiftUI modifier

`.foregroundColor(.white)`

### Drop shadow

If you want to achieve similar drop shadow effect as in the example project. Add `shadow` modifier in `RoundedRectangle` and place it with `BarChartView` to the `ZStack`.

```
ZStack {
    RoundedRectangle(cornerRadius: 5)
        .foregroundColor(.white)
        .padding(5)
        .shadow(color: .black, radius: 5)
    BarChartView()
        .modifying(\.config, value: self.config)
        .modifying(\.config.data.entries, value: self.entries)
        .padding(15)
}.frame(height: 300)
```







Please see example project at `/Examples/BarChartExample-iOS/BarChartExample-iOS.xcodeproj`