Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***
The advanced chart types need the javascript file highcharts_more.js to work.

The advances chart types are:
 * gauge charts 
 * column range charts
 * area range charts
 * bubble charts
as defined in the [SeriesType](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/SeriesType.html) enumeration.

All chart types and the java code needed to create them can be viewed online in the [showcase](http://wicked-charts.org/wicked-charts-showcase-wicket6).

# Using Wicket 
You have nothing to care about, since the Wicket components take care of loading the correct javascript files needed for the chart types. See the [Getting Started](Getting Started) page on how to add a chart to a Wicket component.

# Using JSF 
You have to include the following javascript files manually into your page:
 * current version of jQuery
 * http://code.highcharts.com/highcharts.js
 * http://code.highcharts.com/highcharts-more.js
 * http://code.highcharts.com/modules/exporting.js (if you have added [ExportingOptions](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/ExportingOptions.html)) to your chart.