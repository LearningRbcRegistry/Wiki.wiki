#Maven-   
**Antoine Bour / Oct 16***

### <a href="#chapter-1">1. The Maven Concept        
### <a href="#chapter-2">2. Install Maven</a>
### <a href="#chapter-3">3. First Project</a>
#####<a href="#chapter-3a">a. Maven Lifecycle</a>
#####<a href="#chapter-3b">b. What is an Plugin</a>
#####<a href="#chapter-3c">b. What is an Artifact</a>
#####<a href="#chapter-3d">c. What is a Repository, How it works:</a>
#####<a href="#chapter-3e">e. Exemple:</a>
#####<a href="#chapter-3e">f. Write my own plugin:</a>
___

###<a id="chapter-1">   [1. The Maven Concept](#chapter-1)   

-	Standardisation tool
-	Build tool
-	Project management tool
-	Reporting tool

##<a id="chapter-2">   [2. Install Maven](#chapter-2)</a>

-	https://maven.apache.org/download.cgi
-	Maven 3.3.* = JDK1.7 (set you JAVA_HOME, after maven install, set you path to mvn bin folder) 
-	How to setup?  http://maven.apache.org/xsd/settings-1.0.0.xsd

###<a id="chapter-3">   [3. First Project](#chapter-3)</a>

As a java developper that do no knows maven, my first interest is to make a simple « hello world » application. I'm a junior, so I'm going to ask help to maven. Maven is going to generate this 
project for me thanks to the wished project template.

```bash
mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=my-app -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```
-
Result :

 <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/1.png" />

-	a pom file has been created
-	A project structure respecting the common standards is now available
-	The developer can start to work..
The Project Object Model files contains all informations about my project:

 <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/2.png" />

-	Now, I want more: [What's the lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html "")?
-	My root need is to compile and launch my project:

 <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/3.png" />

-	By the way I have to test it: Same command from “test” folder with Classpath update in order to include the missing library.
-	After that I need to make it independent.
-	At the end, I have to publish it.

	Maven can help to do that very easily: The lifeCycle:
 <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/4.png" />


My first need is only to compile the code:

-	What you used before: 	javac …... with a lot of setup to do it for respecting standards
-	What you have to use now: 	.  The result is the following:

 <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/5.png" />


Thas was my first step. In one cmd, maven facilitates the build. But this is only a small part of my need. In fact, In this example, we have called a plugin goal.

#####<a id="chapter-3a">   a. Maven Lifecycle</a>

In Maven, there are [3 lifecycles](http://maven.apache.org/components/ref/3.3.3/maven-core/lifecycles.html ""):

The **default** lifecycle handles your project deployment, the **clean** lifecycle handles project cleaning, while the **site** lifecycle handles the creation of your project's site documentation.
We are going to focus on the default lifecycle. Once done, the other lifecycles are easy to understand:

**The Default Lifecycle:**

A lifecycle is made of Phases. During the compile phases I use the compiler Plugin to run the compile goal:  *mvn compiler:compile*

<table>
<tr>
    <td><b>Phase</b></td>    
    <td><b>Description</b></td>    
    <td><b>More</b></td>    
</tr>
<tr>
    <td>validate</td>    
    <td>validate the project is correct and all necessary information is available</td>    
    <td>If a important tag is missing in the POM (like artifactId), this will fail :<br><br>
        <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/6.png" />
       
        mvn help:describe -Dcmd=validate

    </td>    
</tr>
<tr>
    <td>compile</td>    
    <td>compile the source code of the project</td>    
    <td rowspan=5 valign="top">
    
What are the detailled lifecycle ?<br>
<br>
I need to understand more. Which plugin-goals are executed in my phase ?<br>
<br>
mvn help:describe -Dcmd=compile (the phase)<br>
<br>
Description of a plugin or a goal :<br>
mvn help:describe -Dcmd=compiler:compile -Ddetail<br>
<br>
More lisibility here<br>
<br>
List of goals of the plugin compiler :<br>
mvn help:describe -Dplugin=compiler<br>
</td>            
</tr>
<tr>
    <td>test</td>    
    <td>test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed</td>    
    <td></td>        
</tr>
<tr>
    <td>package</td>    
    <td>take the compiled code and package it in its distributable format, such as a JAR.</td>    
    <td></td>    
</tr>
<tr>
    <td>install</td>    
    <td>install the package (jar, war...) artifact into the local repository, for use as a dependency in other projects locally</td>    
    <td></td>    
</tr>
<tr>
    <td>deploy</td>    
    <td>done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.</td>    
    <td></td>        
</tr>
</table>

-    Executing a mvn phase (mvn install) will run all precedent phases:

    ```bash
    mvn package = mvn validate + mvn compile + mvn test + mvn package
    ```
-    Execution of a mvn goal will not execute the precend phases:

    ```bash
    mvn compiler:testCompile
    ```
        
    Will only execute it's own task: compile only the java            ressources defined in test             folder.

All goals are executed with the corresponding phase.

#####<a id="chapter-3b">b. What is a Plugin:</a>

-	Plugins are artifacts that provide goals to Maven
-	Each maven action is based on a plugin
-	Here over, each phase is part of  a plugin.

#####<a id="chapter-3c">c. What is an Artifact</a>
It's a project (jar, binary..) uniquely identified by a group Id and an artifact ID unique within a group. As a developper, using maven to build your project, you can consider your project as an artifact.

#####<a id="chapter-3d">d. What is a Repository, How it works</a>


<img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/7.png" />

Your local repository is defined in settings.xml (config file from maven) (often C:\Users\userName\.m2\repository)
The remote enterprise Repository is https://rbcis-sf.fg.rbc.com/artifactory/
Central repositories are https://binary-repositories-comparison.github.io/

After mvn install on your project, you can see that, for the first time, maven is going to download from central repo to your local repo a lot of packages.
In fact these are plugins needed to use maven and plugin defined in your dependencies.
Once downloaded  it will not download it again until a new revision of the concerned project.
Once you want to share you progress in the project to other colleagues, then you should deploy it in the repository. In fact, in the Labs, developers are publishing in git.
The purpose and advantages from a repository are explained here: https://maven.apache.org/repository-management.html

In the labs,  the developers takes their owned code in git, dependancies are in the maven nexus repository.  Jenkins is updating maven with the newer version.

When publishing the code (here, it's done by Jenkins), you have to update the version:

|Version|Description|
|---|---|
|[,3.8.1]|<3.8.1|
|[3.8,4.0]| from 3.8 to 4.0 (excluded)|
|If the project is still in a development phasis, please add SNAPSHOT|A snapshot will contains the date and maven will automatically update the associated dependencies|

-
Ok, Now I want my little application to be portable. My application has to start in dev/test/prod environments with the right profile and without reinstalling maven.

You can use properties in you maven POM. You have to define them in the settings.xml, in the pom itself or in external files. The properties used can be taken from you JAVA environment...

Your properties have to be defined by profile and you have to appli the wished profile to the environment where your application is deployed.

Exemple: Setup the database connectivity, the jvm restriction, the log4j outputs...

Finally, you can ask maven to generate a jar which contains all needed dependencies.

|Kew word|My Definition|Official definition|
|---|---|---|
|Archetyp|Allow the creation of the wished project structure|[Definition](http://maven.apache.org/guides/introduction/introduction-to-archetypes.html "")|
|POM Project Object Model|Declare and define my project structure|[Definition](http://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html "")|
|Dependency (tag in the pom)|Define and manage the list of tools/libraries needed in the project|[Definition](http://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html "")|
|Lifecycle|Process for building a project|[Definition](http://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#Lifecycle_Reference "")|
|Plugin|||
|Repository|||

-
So, in this first project we know a little bit more about the installation,
POM,LifeCycle,plugin,artifact,archetyp,repository and maven properties maven properties.


-	Configurate maven's settings:

The settings.xml file contains all informations that are required for the execution of maven:
-	User informations
-	proxies
-	Repositories
-	profiles
-	….

#####<a id="chapter-3e">   e. Exemple:</a>

The whole project is available here: <span style="color:red"> push it on git. </style>

<table>
<tr>
<td><b>Projet name</b></td>
<td><b>Description</b></td>
<td></td>
</tr>
<tr>
<td><b>simple-podcast</b></td>
<td>Simple java app that retrieve the last podcast based on a RSS file (xml)</td>
<td>This project is independant, works by launching Main.java. <br>We have defined an easy testing case and in order to display the results we have used Velocity. By the way I have used log4j to print the logs of the application.</td>
</tr>
<tr>
<td colspan=2>
-    Dependencies:
<br>-    log4j.jar for logs,
<br>-     dom4j + jaxen,commons-io for manipulating the XML RSS
<br>- -velocity for the shell output template
<br>    -junit in order to test (they can be skipped or configured as
<br>    non-blocking tests)
<br>-    To see the dependencies of a project : mvn dependency:tree
</td>
<td rowspan=2><img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/8.png" height="50%" />
</td>
</tr>
<tr>
<td colspan=2>
Just for fun I want to compile my code in Java1.5:
<img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/9.png"  />
</td>
<td></td>
<td></td>
</tr>
<tr>
<td colspan=3>
Start the program is possible independently:
<img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/10.png"  />
</td>
</tr>
<tr>
<td colspan=3>
Now we are going to create a web app in order to show the result with a browser :
</td>
</tr>
<tr>
<td><b>SimpleWeb</b></td>
<td>Simple web app that use the rss retriever (to adapt with a Service Layer)</td>
<td>This project requires simple-podcast to run</td>
</tr>
<tr>
<td colspan=3>
Finally we create a parent project names simple-parent that contains the 2 projects as « module »
</td></tr>
<tr>
<td colspan=3>
Now, to create a web app showing me hello World. Same kind of project with a jetty server inside (SimpleWeb). For that, we define a server plugin in our pom : jetty.
By the way ,as we user servlet, we have to include the associated plugin in our dependencies (javax.servlet.jsp)
After <i>mvn install</i>, do a mvn jetty:run and open your browser http://localhost:8080/simpleWeb/
</td>
</tr>
<tr>
<td colspan=3>
<img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/11.png"  />
</td>
</tr>
<tr>
<td colspan=3>
It works, but how:
<br>
<img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/maven/12.png"  />
<br>
So, all my project definitions contains the test plugin as dependencies. Let's include it in the simple-parent pom.xml. The will all herit from the parent pom.xml
<br><br>
Dependences from SimplePodcast that are not directly used in SimpleWeb are names Transitive dependencies.
<br><br>
This jUnit dependence can be present in a <dependencyManagement> tag. This tag manages the dependencies for all the project. In other term, it avoid the other project to manage and support the included plugin. This principle is called BOM, for Bill of Material.
<br><br>
In maven, you can not have 3 poms for one same project. Maven is compilating the 3 poms inside a single one that is merged with the superPom which is handling maven dependencies used for the project. This is named the effective pom. This effective pom can be retrieved :
mvn help:effective-pom
<br><br>
Finally, depending on your needs, it possible to exclude dependencies.

</td>
</tr>

</table>

___
<br><br>
What is a Maven wrapper: http://jakub.marchwicki.pl/posts/2015/06/04/maven-wrapper/
<br><br>
___

#####<a id="chapter-3f">   [f. Write my own plugin:](#chapter-3e)</a>#####

-    Git project available [here](https://github.com/Assignment2016/mvnplugin.git "").
-    Usefull commands:

    -    First: Creation of the plugin project through an archetyp:
    -    Second:  To check that the current artifact (in fact the plugin here) the plugin is in repo:

    
```bash
mvn archetype:create -DgroupId=checkArtifactPlugin -DartifactId= checkArtifactPlugin -DarchetypeGroupId=checkArtifactPlugin -DarchetypeArtifactId=maven-archetype-mojo

mvn mavenartifactplugin.mavenartifactcheck:mavenartifactcheck:0.0.1-SNAPSHOT:exists

```

to get the parameter through the console : <pluginGroup>mavenartifactplugin</pluginGroup> in settings.xml

   - To check based on wished parameters
    
```bash
mvn mavenartifactplugin:mavenartifactcheck:0.0.1-SNAPSHOT:exists -Dexists.repository=http://repo1.maven.org/maven2 -Dexists.artifact=junilmkjljt-4.8.2.pom -Dexists.project=junit:junit:4.8.2 -X
```

