Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-wicket7](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-wicket8](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***

Highcharts and thus Wicked Charts support a set of different chart types that are listed in the [SeriesType](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/SeriesType.html) enumeration. The chart types are separated into basic and advanced charts.

For an example of how to create a basic chart with Wicket and JSF please consult the [Getting Started](Getting Started) page.

The basic chart types are:
* area charts
* area spline charts
* column charts
* bar charts
* line charts
* pie charts
* scatter charts
* spline charts
* any combination of the above (see example "Column, line and pie" in the [showcase](http://wicked-charts.org/wicked-charts-showcase-wicket6)

All chart types and the java code needed to create them can be viewed online in the [showcase](http://wicked-charts.org/wicked-charts-showcase-wicket6).

# Defining the chart type globally
If you want all series within your chart to have the same chart type, you can define the type in the [ChartOptions](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/ChartOptions.html) of a chart:

```java
options.setChartOptions(new ChartOptions()
  .setType(SeriesType.AREA));
```

# Defining the chart type for each series
If you have more than one series in a chart that are supposed to be of a different type, you can set the type for each [Series](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/series/Series.html) separately:

```java
options.addSeries(new SimpleSeries()
  .setType(SeriesType.AREA)
  .setData(1,2,3));

options.addSeries(new SimpleSeries()
  .setType(SeriesType.LINE)
  .setData(1,2,3));
```

# Using Wicket
You have nothing to care about other that adding your [Options](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/Options.html) object to the [Chart](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/wicket6/highcharts/Chart.html) component as described on the [Getting Started](Getting Started) page. The Wicket components take care of loading the correct javascript files needed for the chart types.

# Using JSF
You have to include the following javascript files manually into your page:
* current version of jQuery
* http://code.highcharts.com/highcharts.js
* http://code.highcharts.com/modules/exporting.js (if you have added enabled [ExportingOptions](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/ExportingOptions.html) to your chart)