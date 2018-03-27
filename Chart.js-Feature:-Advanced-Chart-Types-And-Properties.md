Supported by: 
  [wicked-charts-wicket7](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket7%22)
***

Chart.js and thus Wicked Charts also support advanced chart features.

The advanced chart types are:

* Bubble Chart
* Combo Bar Line
* Progress Bar Chart
* Data Labelling Plugin Chart
* Stacked Group Bar Chart
* Stacked Line
* Dataset Line
* Area Line Boundaries
* Time Series Chart
* Time Series Combo Chart

The advanced chart configuration properties are:

* Point Styles
* Point Sizes
* Line Styles
* Line Interpolation
* HTML Tooltips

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