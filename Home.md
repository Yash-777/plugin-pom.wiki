#### [Plugin tutorial](https://wiki.jenkins.io/display/JENKINS/Plugin+tutorial)

Jenkins defines extensibility points, which are interfaces or abstract classes that model an aspect of a build system. Those interfaces define contracts of what need to be implemented, and Jenkins allows plugins to contribute those implementations.

Some of the jenkins plugins:
 * [vncviewer-plugin](https://github.com/jenkinsci/vncviewer-plugin/blob/master/pom.xml)
 * [selfie-trigger-plugin](https://github.com/jenkinsci/selfie-trigger-plugin/blob/master/pom.xml)
 * [maven-hpi-plugin](https://github.com/jenkinsci/maven-hpi-plugin)

---

### Setting up a productive environment with your IDE

#### Eclipse

As Jenkins plugins are Maven projects, Eclipse users have two ways to load a Jenkins plugin project. One is to use **`m2e`**, which tries to make Eclipse understand Maven "natively", and the other is to use Maven Eclipse plugin, which makes Maven generate Eclipse project definitions. At the moment, unless you have some prior experience with m2e, we currently recommend plugin developers to go with the Maven Eclipse plugin.

If you encounter this error please upgrade to Eclipse Neon.2 (4.6.2) or higher (Bug [495598](https://bugs.eclipse.org/bugs/show_bug.cgi?id=495598)). `eclipse-jee-neon-2-win32-x86_64.zip`

#### Unbound Classpath Variable M2_REPO in Eclipse
To fix this issue:
```
Open the Eclipse Preferences menu [Window - Preferences]
Got to [Java - Build Path - Classpath Variables]
Click 'New' and set its name as M2_REPO
Click 'Folder' and select your Maven repository folder.
```
This is normally in your home folder in '.m2/repository'


---

Jenkins [Github Plugin](https://github.com/jenkinsci/github-plugin/tree/master)
```xml
<parent>
    <groupId>org.jenkins-ci.plugins</groupId>
    <artifactId>plugin</artifactId>
    <version>2.6</version>
    <relativePath />
</parent>
```

**Java Doc errors**: To fix the `javadoc errors`. If for some reason that is not possible (ie: auto generated source code) then you can disable this check by `JEP 172: `[`DocLint`](http://openjdk.java.net/jeps/172)
```xml
<modelVersion>4.0.0</modelVersion>

<profiles>
  <profile>
    <id>java8-doclint-disabled</id>
    <activation>
      <jdk>[1.8,)</jdk>
    </activation>
    <properties>
      <additionalparam>-Xdoclint:none</additionalparam>
      <!-- For maven-javadoc-plugin 3.0.x use: <doclint>none</doclint> -->
    </properties>
  </profile>
</profiles>
```



