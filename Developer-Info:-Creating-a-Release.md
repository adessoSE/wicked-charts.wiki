In main folder run the following commands:

* **mvn versions:set -DnewVersion=NEW_VERSION** to update the version
* **mvn clean license:format** to add the license headers to all source files
* **mvn javadoc:jar source:jar** to create javadoc artifacts 
* **mvn javadoc:aggregate -DoutputDirectory=apidocs** to update the Javadoc

Check in everything.

