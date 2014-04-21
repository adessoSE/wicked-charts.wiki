Supported by: 
* [wicked-charts-wicket14](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket14%22)
* [wicked-charts-wicket15](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket15%22)
* [wicked-charts-wicket6](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-wicket6%22)
* [wicked-charts-jsf21](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicked-charts-jsf21%22)

***

Wicked Charts provides an API for localizing certain elements of your charts. The class to use for this is [LanguageOptions](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/options/LanguageOptions.html). To localize a chart you currently have to create a [Theme](http://thombergs.github.io/wicked-charts/apidocs/com/googlecode/wickedcharts/highcharts/theme/Theme.html) and add your LanguageOptions via setLang(). 

# Specify localized Strings in Java code
Example Code to create a Theme with LanguageOptions:

```java
Options options = ... // create your chart options
LanguageOptions lang = new LanguageOptions();
lang.setResetZoom("Reset Zoom");
lang.setLoading("Loading...");
// ... translate other words via setter methods...
Theme theme = new Theme();
theme.setLang(lang);
```

Then simply add the Theme to your chart as described [here](Using Themes)

