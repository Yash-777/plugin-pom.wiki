#### Creating a New Plugin <sup>[Step-by-Step](http://codeandme.blogspot.com/2018/11/jenkins-1-ide-setup-and-empty-plugin.html)</sup>

To start developing a new Jenkins plugin, use an IDE (below), or if you are more comfortable with Maven, run the following command:
```cmd
E:\JenkinsPlugin>
$ mvn archetype:generate -Dfilter=io.jenkins.archetypes:empty-plugin
```

This will ask you a few questions, like the groupId (the Maven jargon for the package name) and the artifactId (the Maven jargon for your project name), then create a skeleton plugin from which you can start with.

```
1: remote -> io.jenkins.archetypes:empty-plugin (Skeleton of a Jenkins plugin with a POM and an empty source tree.)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): : 1
Choose io.jenkins.archetypes:empty-plugin version:
1: 1.0
2: 1.1
3: 1.2
4: 1.3
5: 1.4
Choose a number: 5: 5

Define value for property 'groupId' unused: : com.github.jenkins
Define value for property 'artifactId': SimplePlugin
Define value for property 'version' 1.0-SNAPSHOT: : 1.0
Define value for property 'package' unused: : com.github.jenkins
Confirm properties configuration:
groupId: com.github.jenkins
artifactId: SimplePlugin
version: 1.0
package: com.github.jenkins
 Y: : Y
[INFO] ----------------------------------------------------------------------------
[INFO] Using following parameters for creating project from Archetype: empty-plugin:1.4
[INFO] ----------------------------------------------------------------------------
[INFO] Parameter: groupId, Value: com.github.jenkins
[INFO] Parameter: artifactId, Value: SimplePlugin
[INFO] Parameter: version, Value: 1.0
[INFO] Parameter: package, Value: com.github.jenkins
[INFO] Parameter: packageInPathFormat, Value: com/github/jenkins
[INFO] Parameter: package, Value: com.github.jenkins
[INFO] Parameter: version, Value: 1.0
[INFO] Parameter: groupId, Value: com.github.jenkins
[INFO] Parameter: artifactId, Value: SimplePlugin
[INFO] Project created from Archetype in dir: E:\JenkinsPlugin\SimplePlugin
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 08:50 min
[INFO] Finished at: 2019-02-19T16:19:56+05:30
[INFO] Final Memory: 15M/169M
[INFO] ------------------------------------------------------------------------
```
We just created the basic skeleton files and could start working right away. But as we want to do it the eclipse way we need to convert the project to a proper eclipse project. Therefore change into the created project directory and execute:

```cmd
E:\JenkinsPlugin\SimplePlugin>
$ mvn -DdownloadSources=true -DdownloadJavadocs=true -DoutputDirectory=target/eclipse-classes eclipse:eclipse
```
The first run might take some time as maven has to fetch tons of dependencies. So sit back and enjoy the show...

Once this step is done we can import our project using the Eclipse import wizard using `File / Import...` and then select General/Existing Projects into WorkSpace. On the following page select the project folder that was created by maven.

#### Update configuration files

The created `pom.xml` file for our plugin provides a good starting point for development. Typically you might want to update it a little before you actually start coding. Fields like name, description, license should be pretty clear. More interesting is

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.jenkins-ci.plugins</groupId>
        <artifactId>plugin</artifactId>
        <version>3.4</version>
        <relativePath />
    </parent>
    <groupId>io.jenkins.plugins</groupId>
    <artifactId>SimplePlugin</artifactId>
    <version>1.0</version>
    <packaging>hpi</packaging>
    <properties>
        <jenkins.version>2.7.3</jenkins.version>
        <java.level>7</java.level>
    </properties>
    <name>TODO Plugin</name>
    <description>TODO</description>
    <licenses>
        <license>
            <name>MIT License</name>
            <url>https://opensource.org/licenses/MIT</url>
        </license>
    </licenses>
    
    <repositories>
        <repository>
            <id>repo.jenkins-ci.org</id>
            <url>https://repo.jenkins-ci.org/public/</url>
        </repository>
    </repositories>
    <pluginRepositories>
        <pluginRepository>
            <id>repo.jenkins-ci.org</id>
            <url>https://repo.jenkins-ci.org/public/</url>
        </pluginRepository>
    </pluginRepositories>
</project>
```

Upgrading the java level to 8 should be pretty safe these days. Further Jenkins `2.7.3` is really outdated. To check out which versions are available you may browse the [`jenkins artifactory server`](https://repo.jenkins-ci.org/webapp/#/artifacts/browse/tree/General/releases/org/jenkins-ci/main/jenkins-war). Open the jenkins-war node and search for a version you would like to use.

> I further adapt the **`.project`** file and remove the groovy Nature as this would trigger install requests for groovy support in eclipse. As we are going to write java code, we do not need groovy.

Plugin WorkSpace Layout

```
SimplePlugin/
src/main/java      « Java source files of the plugin.
src/main/resources « Jelly/Groovy views of the plugin. See this document for more about it.
src/main/webapp    « Static resources of the plugin, such as images and HTML files.
```
