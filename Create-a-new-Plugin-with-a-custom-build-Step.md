> > Build Name Setter Plugin - Jenkins [With UserName as Prefix | Suffix]

 * [Green Balls](https://wiki.jenkins.io/display/JENKINS/Green+Balls)

#### Create a new Plugin with a custom build Step <sup>[wiki.jenkins.io](https://wiki.jenkins.io/display/JENKINS/Create+a+new+Plugin+with+a+custom+build+Step)</sup> <sup>Jenkins-Version: 2.89.4</sup>

###### Setup project structure
Jenkins uses Maven for both the core and all plugins. Custom plugins are used to generate code and configuration and help developers get a productive environment.

For this tutorial, we will not use the **`hpi:create`** maven goal that creates a plugin skeleton, so that we can better describe all elements of the plugin structure.

> pom.xml « The project descriptor has nothing surprising if you're used to Maven. It just extends the common jenkins plugin parent POM

The hpi packaging is the custom format used by Jenkins to distribute plugins.

###### Directory structure
Your project will follow the standard maven directory structure, including a src/main/webapp folder for static resources that the plugin will contribute to Jenkins UI.

```
pom.xml
|_ src
   |_ main
   |   |_ java
   |   |_ resources
   |   |_ webapp
   |_ test        (...)
```