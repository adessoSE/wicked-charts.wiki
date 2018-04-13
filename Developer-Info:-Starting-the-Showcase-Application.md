In the showcase folder you will find a couple example applications. This is how you can start them:

# wicked-charts-showcase-jsf21
1. Clone this Git repository
2. Build Gradle project wicked-charts-showcase-jsf21
3. Deploy the war to some Servlet Engine like Jetty or Tomcat
4. Go to localhost:8080 (or the URL where you deployed the application)

# wicked-charts-wicket14 - wicked-charts-wicket6
1. Clone this Git repository
2. Build Gradle project wicked-charts-showcase-wicketXXX
3. In your IDE, start the Java class "Start.java", which will start up an embedded Jetty server.
4. Go to localhost:8080

# wicked-charts-wicket7
1. Clone this Git repository.
2. Run ```gradle build publishToMavenLocal``` in the root directory of the project.
3. Run ```gradle build wicked-charts-showcase-wicket7:bootRun``` inside the showcase directory.
4. Go to localhost:8080

***
Note for IntelliJ Idea Users: If you get a `java.io.FileNotFoundException: src/main/webapp` when you run the Start class you may have to change the working directory of your run-configuration to the wicked-charts-showcase-xxx directory.
