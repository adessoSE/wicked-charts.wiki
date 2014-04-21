Supported by: 
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)

***
Highcharts and Wicked Charts support zooming (see [ChartOptions.setZoomType()](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/ChartOptions.html#setZoomType(com.googlecode.wickedcharts.highcharts.options.ZoomType))). The user may select a portion of the x or y axis of a chart.

Highcharts provides the selection event to hook into and respond to the selection the user made (see [http://api.highcharts.com/highcharts#chart.events.selection](http://api.highcharts.com/highcharts#chart.events.selection)). Wicked Charts provides the  [SelectionFunction](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/interaction/SelectionFunction.html) to respond to this event on the server side.

# Using SelectionFunction
The [SelectionFunction](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/interaction/SelectionFunction.html) must be added to the selection Event of the [ChartOptions](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/ChartOptions.html) as follows:

```java
chartOptions
        .setEvents(new Events()
            .setSelection(new SelectionFunction(this) {

              @Override
              public void onSelect(final SelectionEvent event) {
                 // do whatever you want with the 
                 // data provided in the event
              }
            }));

```

== AJAX with Wicket 6.x ==
Using Wicket 6, you can also access the Wicket AjaxRequestTarget on the server side to implement partial page updates. You simply have to cast the SelectionEvent to [WicketSelectionEvent](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/wicket6/highcharts/features/selection/WicketSelectionEvent.html) as follows:

```java
events.setSelection(new SelectionFunction(options){
  @Override
  public void onSelect(SelectionEvent event) {
    WicketSelectionEvent wicketEvent = (WicketSelectionEvent) event;
    AjaxRequestTarget target = wicketEvent.getAjaxRequestTarget();
           
    // re-render some component
    target.add(...);
  }
}
```