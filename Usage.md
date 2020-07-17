## Chart Configuration

Declare `ChartConfiguration` class in your view for all chart modifications.

`let config = ChartConfiguration()` 

## Chart data

`ChartDataEntry` class represents a single entry in the chart with x- and y- coordinate. Prepare an array of entries for adding to the chart.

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

*Note: `frame` is a default SwiftUI view modifier.*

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

## Styling axes

You can set `labelsColor`, `ticksColor`, `labelsCTFont` and `ticksDash` for both axes.

```
.modifying(\.config.xAxis.labelsColor, value: .gray)
.modifying(\.config.xAxis.ticksColor, value: .gray)
.modifying(\.config.xAxis.labelsCTFont, value: CTFontCreateWithName(("SFProText-Regular" as CFString), 10, nil))
.modifying(\.config.xAxis.ticksDash, value: [2, 4])
```

*Note: you need to use `CTFont` because `Font` doesn't support attributed string size.*

### y- Axis

You can define custom value formatter if you want to format y- values.

```
.modifying(\.config.yAxis.formatter, value: { (value, decimals) in
    let format = value == 0 ? "" : "b"
    return String(format: "%.\(decimals)f\(format)", value)
})
```

Also, there is `minTicksSpacing` property which defines minimum spacing between the ticks in pixels.

`.modifying(\.config.yAxis.minTicksSpacing, value: 30.0)`

### x- Axis

You can set horizontal `ticksInterval` to increase spacing between the bars. For example, if you need to show quarterly earnings by year.

`.modifying(\.config.xAxis.ticksInterval, value: 4)`

*Note: x- axis handles labels overlapping itself by incrementing interval by 1 until all labels are fitted.*


## Example

Please see example project at `/Examples/BarChartExample-iOS/BarChartExample-iOS.xcodeproj`