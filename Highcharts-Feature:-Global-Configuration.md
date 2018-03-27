Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***

Global configuration is a feature of [Highcharts](www.highcharts.com) to define configration parameters globally for all charts on a page. 

# Using Wicket 
Simply add a [Global](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/Global.html) configuration toyour chart Options. The Wicket component will automatically call the required javascript to tell Highcharts to use the global configuration.

```java
options.setGlobal(new Global()
  .setUTC(Boolean.FALSE));
```

Note that if multiple charts on the same page each define a [Global](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/Global.html) configuration, the last one will win and override all others!

# Using JSF 
Adding a [Global](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/Global.html) configuration currently has no effect using JSF. You have to define global configuration manually in javascript:

```java
Highcharts.setOptions({                                          
    global : {
              useUTC : false
             }
  });
```