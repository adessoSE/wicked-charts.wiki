Supported by: 
  [wicked-charts-wicket7](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket7%22)
***

Chart.js and thus Wicked Charts support a range of different charts.

For an example of how to create a basic chart with Wicket and JSF please consult the [Getting Started](Getting Started) page.

The basic chart types are:
* area charts
* column charts
* bar charts
* line charts
* pie charts
* scatter charts

# Adding a Chart in Wicket

```html
<!-- HTML code -->
<div wicket:id="chart"/>
```

```java
Options options = new Options();
options.setType(ChartType.LINE)
options.setTitle(new Title("My Chart"));
add(new Chart("chart", options));
```