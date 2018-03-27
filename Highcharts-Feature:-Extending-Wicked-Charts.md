Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***
Sometimes you may find some cool feature of Highcharts that is not (yet) supported by Wicked Charts because the Wicked Charts wrapper classes do not contain the fields you expect. 

# Extending a wrapper class
Let's say for example, that Highcharts has added the (fictional) option "backgroundColor" to the "chart" javascript object (for a documentation of the Highcharts objects see http://api.highcharts.com).

You can simply extend the [ChartOptions](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/ChartOptions.html) class like this:

```java
public class MyChartOptions extends ChartOptions {

	private ColorReference backgroundColor;

	@Override
	public ChartOptions setBackgroundColor(final ColorReference backgroundColor) {
		this.backgroundColor = backgroundColor;
		return this;
	}

	@Override
	public ColorReference getBackgroundColor() {
		return this.backgroundColor;
	}
}
```

If you use your own MyChartOptions class when constructing the options of a chart now, the new field "backgroundColor" will automatically be rendered in Wicked Chart's JSON output.