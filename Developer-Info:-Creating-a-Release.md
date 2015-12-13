In main folder run the following commands:

* **mvn versions:set -DnewVersion=NEW_VERSION** to update the version
* **mvn clean license:format** to add the license headers to all source files
* **mvn javadoc:jar source:jar** to create javadoc artifacts 
* **mvn javadoc:aggregate -DoutputDirectory=apidocs** to update the Javadoc

Check in everything.

Follow instructions at http://wickedsource.org/2013/09/23/releasing-your-project-to-maven-central-guide/ to create a keypair.

Create a settings.xml with your sonatype username and password (see article in link above).

Run **mvn clean deploy -Dgpg.passphrase=YOUR_GPG_PASSPHRASE -s settings.xml -DperformRelease=true** to deploy the artifacts to a staging repository on sonatype nexus.

Go to Staging Repository view on https://oss.sonatype.org and close the repository after checking that all artifacts are there. Once it is closed, release it.

