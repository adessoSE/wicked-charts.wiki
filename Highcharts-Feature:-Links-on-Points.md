Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***

You can redirect the user to a different URL when she clicks on a point in a series of your chart by using the class [RedirectFunction] (http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/functions/RedirectFunction.html):

```java
options.addSeries(new PointSeries()
  .setData(new Point(1,2)
    .setEvents(new Events()
      .setClick(new RedirectFunction("https://github.com/thombergs/wicked-charts"))));

```