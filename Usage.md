## Chart Configuration

Declare `ChartConfiguration` class in your view for all chart modifications.

`let config = ChartConfiguration()` 

## Chart data

`ChartDataEntry` class represents a single entry in the chart with x- and y- coordinate. Prepare an array of entries for adding to the chart.

`self.config.data.entries = newEntries`

## Creating the View

```
BarChartView(config: self.config)
    .onAppear() {
        self.config.data.entries = self.createEntries()
    }
    .frame(height: 300)
```

*Note: `frame` is a default SwiftUI view modifier.*

## Styling chart

### Background colour

You can set background colour by using default SwiftUI modifier

`.foregroundColor(.white)`

### Label's Font

You can set labels font for both axes

`self.config.labelsCTFont = CTFontCreateWithName(("SFProText-Regular" as CFString), 10, nil)`

*Note: you need to use `CTFont` because `Font` doesn't support attributed string size.*

### Animation

You can apply nice animation for your chart by using default SwiftUI modifier

```
BarChartView(config: self.config)
    .onAppear() {
        self.config.data.entries = self.createEntries()
    }
    .animation(.easeInOut)
    .frame(height: 300)
```

### Reactive data changes

You can update your chart reactively by modifying `config` property

```
BarChartView(config: self.config)
    .onTapGesture {
        self.config.data.entries = self.createEntries()
    }
    .frame(height: 300)
```

### Drop shadow

If you want to achieve similar drop shadow effect as in the example project. Add `shadow` modifier in `RoundedRectangle` and place it with `BarChartView` to the `ZStack`.

```
ZStack {
    RoundedRectangle(cornerRadius: 5)
        .foregroundColor(.white)
        .padding(5)
        .shadow(color: .black, radius: 5)
    BarChartView(config: self.config)
        .onAppear() {
            self.config.data.entries = newEntries
        }
        .padding(15)
}.frame(height: 300)
```

## Styling axes

You can set `labelsColor`, `ticksColor`, `labelsCTFont` and `ticksDash` for both axes.

```
self.config.xAxis.labelsColor = .gray
self.config.xAxis.ticksColor = .gray
self.config.xAxis.ticksDash = [2, 4]
```

### y- Axis

You can define custom value formatter if you want to format y- values.

```
self.config.yAxis.formatter = { (value, decimals) in
    let format = value == 0 ? "" : "b"
    return String(format: "%.\(decimals)f\(format)", value)
}
```

Also, there is `minTicksSpacing` property which defines minimum spacing between the ticks in pixels.

`self.config.yAxis.minTicksSpacing = 30.0`

### x- Axis

You can set horizontal `ticksInterval` to increase spacing between the bars. For example, if you need to show quarterly earnings by year.

`self.config.xAxis.ticksInterval = 4`

*Note: x- axis handles labels overlapping itself by incrementing interval by 1 until all labels are fitted.*


## Example

Please see example projects at `~/Examples`