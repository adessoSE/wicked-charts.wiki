Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***

Sometimes it may be necessary to override the javascript depencencies that come with the Wicked Charts components, because you already have a different version of highcharts or jQuery in your project.

== Using Wicket ==
The Wicket components manage their javascript dependencies themselves. If you need to change one of the dependencies, simply call one of the setter methods on [JavaScriptResourceRegistry](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/wicket6/JavaScriptResourceRegistry.html). This should be done once per application start, for example in the init method of your Wicket application class:

```java
JavaScriptResourceRegistry.getInstance().setHighchartsReference(...);
JavaScriptResourceRegistry.getInstance().setHighchartsExportingReference(...);
JavaScriptResourceRegistry.getInstance().setHighchartsMoreReference(...);
JavaScriptResourceRegistry.getInstance().setJQueryReference(...);
```

== Using JSF ==
Using JSF, you have to manually include the javascript dependencies in your HTML anyway, so it's your choice which javascript files to include.