Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)

***

You can change the content of a chart via AJAX, for example when the user clicks on a link or button. Note that this feature is different from the [Drilldown](Drilldown) feature, since the source of the triggering event is outside of the chart as where in the drilldown scenario, the event source is a point within the chart.

# Using Wicket 

You can simply exchange the options of a [Chart](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/wicket6/highcharts/Chart.html) component and update the Chart component via AJAX. For example, you could implement a Wicket AjaxLink like this:

```java
public class ModifyChartLink extends AjaxLink<Void>{

  private Chart chart;

  private Options newOptions;

  public ModifyChartLink(Chart chart, Options newOptions){
    this.chart = chart;
    this.newOptions = newOptions;
  }

  @Override
  public void onClick(final AjaxRequestTarget target){
    this.chart.setOptions(newOptions);
    target.add(this.chart);
  }

}
```