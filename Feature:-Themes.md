Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***

Themes make it possible to encapsulate certain attributes of a chart and reuse them in other charts. To create a theme, you need to create an instance of the [Theme](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/theme/Theme.html) class and configure it by calling its setters like this:

```java
Theme myTheme = new Theme();
// define the first three colors for all charts
myTheme.addColor(new HexColor("#00FF00"));
myTheme.addColor(new HexColor("#FF0000"));
myTheme.addColor(new HexColor("#0000FF"));
// defining the titles
myTheme.setTitle("My Chart");
myTheme.setSubtitle("All charts using this theme will have this subtitle");
// ...
```
# Using Wicket
Using Wicket, you simply pass your theme to the [Chart](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/wicket6/highcharts/Chart.html) component when creating it:

```java
Chart chart = new Chart("chart", options, theme);
add(chart);
```

# Using JSF
Using JSF, you can pass the theme via xhtml tag:

```html
<wc:chart id="chart" options="#{backingbean.options}" theme="#{backingbean.theme}"/>
```