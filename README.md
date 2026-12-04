# How to Render a Stripline Behind the Series in Syncfusion Blazor Chart

## Overview

This sample demonstrates how to render a stripline behind chart data series using Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts). The implementation configures a stripline on the primary X-axis and uses the `ZIndex.Behind` setting to ensure the stripline is displayed underneath the chart series.

This approach is useful for highlighting specific ranges, time periods, or categories without obscuring the plotted data. The sample uses a column chart bound to a collection of weather data and visually emphasizes a region of the chart through a configurable stripline.

## Features

- **StripLine support** - Demonstrates how to add StripLines to highlight specific ranges or threshold areas within a chart.
- **Background stripLine rendering** - Renders StripLines behind chart series to ensure data points remain clearly visible.
- **Range highlighting** - Emphasizes important value ranges, target zones, or reference regions for improved data analysis.
- **Enhanced data visualization** - Improves chart readability by visually separating significant sections of the plotting area.
- **Customizable stripLine appearance** - Supports configuring colors, opacity, borders, text, and positioning to match application requirements.
- **Threshold and Benchmark indication** - Highlights critical limits, acceptable ranges, and performance targets directly within the chart.
- **Non-intrusive visual guidance** - Provides contextual information without obscuring chart data or affecting series rendering.
- **Interactive Chart experience** - Combines StripLines with chart features such as tooltips, legends, zooming, and panning.
- **Syncfusion Chart integration** - Showcases StripLine customization capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Stripline.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Stripline.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

**Home.razor**:

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart>
    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category">
        <ChartStriplines>
            <ChartStripline StartFromAxis="true" Size="4" ZIndex="ZIndex.Behind" Opacity="0.5" Color="green" />
        </ChartStriplines>
    </ChartPrimaryXAxis>

    <ChartSeriesCollection>
        <ChartSeries Type="ChartSeriesType.Column" DataSource="@WeatherReports" XName="X" YName="Y">
        </ChartSeries>
    </ChartSeriesCollection>
</SfChart>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double Y { get; set; }
    }

    public List<ChartData> WeatherReports = new List<ChartData>
    {
        new ChartData { X = "Sun", Y = 28 },
        new ChartData { X = "Mon", Y = 27 },
        new ChartData { X = "Tue", Y = 33 },
        new ChartData { X = "Wed", Y = 36 },
        new ChartData { X = "Thu", Y = 28 },
        new ChartData { X = "Fri", Y = 30 },
        new ChartData { X = "Sat", Y = 31 }
    };
}

```

The following image screenshot illustrates the output of the above code snippet.

**Output:**

![Stripline-behind-series-in-Blazor-chart](/stripline-behind-series.png)
 
## Conclusion

We hope you enjoyed learning how to render stripline behind the series in Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/pricing?category=ui-components) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/support/tickets/create), or [feedback portal](https://www.syncfusion.com/feedback/chart-sdk). We are always happy to assist you!