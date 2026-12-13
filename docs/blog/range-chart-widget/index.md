# How to show a range of values in a Flare widget

Use a range chart to show the low and high in each interval. Supply a title, unit and labels to turn the same layout into a response-time chart.

[Flare](https://aayush9029.github.io/flare-releases/blog/range-chart-widget/) · Aayush Pokharel · 2026-12-13

Averages hide short spikes. If a request took anywhere from 35 to 210 milliseconds in one minute, a single 70 ms figure loses both ends of that range. In Flare, the height of each mark can show that spread.

![A range chart with a heart icon, an 87 BPM sample reading and a row of vertical marks](https://aayush9029.github.io/flare-releases/media/guides/range-chart-sample-values.webp)

The example above uses a heart symbol and BPM. The title, symbol, color, main value, units and chart samples are separate inputs. You can reuse the same layout for a service dashboard.

## What do I send to Flare?

Ask for a `range_chart` widget with the following data. Each row has a time label, a lower value in `low` and an upper value in `number`. The top-level value describes the most recent interval.

```json
{
  "template": "range_chart",
  "title": "Response time",
  "symbol": "bolt.horizontal.fill",
  "color": "#557BF4",
  "unit": "ms",
  "value": "39–52",
  "subtitle": "Latest minute",
  "items": [
    { "title": "10:00", "low": 32, "number": 48, "value": "32–48" },
    { "title": "10:01", "low": 35, "number": 210, "value": "35–210" },
    { "title": "10:02", "low": 39, "number": 52, "value": "39–52" }
  ]
}
```

## Why include a text value as well?

Select the middle mark. The label **35–210 ms** tells you both endpoints without estimating their positions. The numeric fields still determine the drawing. Keep the rows in chronological order and use intervals of the same length.

For a single measurement per interval, supply one number per sample. For a build that changes stage, a [deployment status card](https://aayush9029.github.io/flare-releases/blog/deployment-status-mcp/) can tell the story more clearly.
