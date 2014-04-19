Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***

# Using Wicket
The Wicket components of Wicked Charts by default load the jQuery and Highcharts javascript files from the web which causes problems if you want to access your application via HTTPS/SSL, since the javascript files will then be loaded from a different source.

To solve this problem, you have to download the javascript files yourself and provide them to the [JavaScriptResourceRegistry](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/wicket6/JavaScriptResourceRegistry.html) class as described [here](https://github.com/thombergs/wicked-charts/wiki/Feature:-Different-JQuery-and-Highcharts-Versions).