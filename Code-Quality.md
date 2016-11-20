#Code Quality -**good code is like good coffee**-   
**Antoine Bour / Oct 16***

###   [1. Principle](#chapter-1)        
###   [2. Why it's important](#chapter-2)
###   [3. Code coverage](#chapter-3)
###   [4. SQALE (Software Quality Assessment based on Lifecycle Expectations) ](#chapter-4)
###   [5. List of tools ](#chapter-5)
###   [6. TDD ](#chapter-6)
###   [7. Agile test pyramid ](#chapter-7)
###   [8. Sonar as a product ](#chapter-8)
###   [9. Maven jacoco plugin ](#chapter-9)
###   [10. JsHint for SublimeText ](#chapter-10)
###   [11. SonarLint for Eclipse ](#chapter-11)
###   [12. References ](#chapter-12)


___

###<a id="chapter-1">1. Principle </a> ###

-	Bad code :
    -	Making good code not the priority
    -	Good code began to be old, unsynchronized, with deprecated dependences..
-	How to make good code… Respect this order: (Steward Digital’s 4 core quality principles):
    -	TDD / Test Driven Development 
        -	Complies with requirements
        -	Test only a unit (not a class, the smaller part of code)
        -	TrustWorthiness, maintainability, readability, extensibility, documented
            AAA (Arrange, act, assert)

-	DRY /  Don’t Repeat yourself
-	YAGNI / You Aint Gonna Need It (do not add not required code)
    -	Bad code proposes too much. Respect the patterns.
    -	KISS: Keep it simple, stupid. Your code has to be easy to read and support for others:
        -	Not too much dependencies
        -	Small
        -	Expressive
-	Single Responsibility principle 
    -	In facts:
        -	Descriptive names
        -	Documents and comments
        -	DRY
        -	Check errors and respond to them
        -	Splitted and short code.
        -	Do not overdesign
        -	Consistence
        -	Efficient
        -	… and with unit tests.
        -	Portable and buildable
        -	Versionning control

-

<img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/codereview.png" width="450" height="250" />


###<a id="chapter-2">   [2. Why it's important](#chapter-2)</a>  ###

-	Client satisfaction
-	Release date respect
-	Support, maintainability
-	Readability and extensibility
-	Software quality
-	No need of top developpers for extensions
-	Reduce costs
-	Audits
-	Competitive advantage
-	Collaboration in the team


###<a id="chapter-3">   [3. Code coverage](#chapter-3)</a>###
How many percent of code is executed while automated tests are running.		Helps on unit testing coverage…but depends on quality of written tests: Are each parameter values covered by the junits?

###<a id="chapter-4">   [4. SQALE (Software Quality Assessment based on Lifecycle Expectations) ](#chapter-4)<a/>###

-	Evaluation of software quality and technical debt.
-	Applicable to all representations of a software (from UML to code)
-	Quality requirement for a software:
    -	Atomic
    -	Unambiguous
    -	Non redundant
    -  Justifiable
    -	Acceptable
    -  Implementable
    -	Principles:
       -   	Non remediation function (fix immediately,not later)
       -	Index density:

    <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/SQALE.png" width="650"        height="225" />
    
    -	Conformity rules in order to meet the SQALE method
    -	Example for java language:

  <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/java.png" width="700"        height="300" />

###<a id="chapter-5">   [5. List of tools ](#chapter-5)</a>###

-	Collaborator
-	Visual Studio TFS
-	Crucible
-	Gerrit
-	CodeReviewer


###<a id="chapter-6">   [6. TDD Test Driven Development ](#chapter-6)</a>###

-    Traditional method: Code then test.
-    TDD: Test code then code.
    -	RGR:
        -	Red: Write a test code that fails
        -	Green: Write the code that validate the test
        -	Refractor: rework the code to level-up the quality
-	5 steps:
    -	Write a test case
    -	Execute it, should fail because the code has not been written yet
    -	Write the implementation based on the junits.
    -	Execute the test. They should be successed.
    -	Rework the code to enhance the quality
-	Pros:
    -	Test units are really written
    -	Code is more efficient, done in more little steps… and other code quality requirements.
    -	Clarify the way to produce the code
    -	Test reporting and automation
    -	No regression testing
•	Cons:
    -	Don’t think that it helps to create a 100% covered test suite (and regression suite)
    -	This will not replace business testing
    -	Not all developers are test-fans!
    -	Test suite can be long to execute

###<a id="chapter-7">   [7. Agile test pyramid ](#chapter-7)</a>###

  <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/agiletestpyram.jpg" width="600"        height="300" />

###<a id="chapter-8">   [8. Sonar as a product ](#chapter-8)</a>###

Non exhaustive list of plugins:

|Tool|Link|
|---|---|
|Sonar Squid|	http://www.sonarsource.org/|
|Checkstyle|	http://checkstyle.sourceforge.net|
|PMD|	http://pmd.sourceforge.net|
|Findbugs|	http://findbugs.sourceforge.net/|
|Cobertura|	http://cobertura.sourceforge.net|
|JaCoCo|	http://www.eclemma.org/jacoco/index.html|
|Clover|http://www.atlassian.com/software/clover|
|Surefire|	http://maven.apache.org/plugins/maven-surefire-plugin|
In the lab, jenkins is on xl15srv0008 and sonar is configured in the settings.xml from Jenkins

**Install in local**
-	Update of wrapper.conf of sonar folder in order  to point to  1.8 jdk version. 
-	The server is launched locally with  sonar\bin\windows-x86-64\StartSonar.bat
-	In the maven settings, add the following in the maven settings:

  <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/pluginMaven.png" width="500"        height="200" />

-    Add the following in the wished pom:

  <img src="C:/Users/antoine/Desktop/LABTRAINING/ListDocs/codeQuality/plugin2.png" width="750"        height="30" />
    
-	Mvn sonar:sonar: results are builds and published to sonar
-	Another option is to configure the pom to do it automatically during the verification step:

  <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/plugin3.png" />
    
-	Another option is to configure the pom to do it automatically during the verification step:

###<a id="chapter-9">   [9. Maven jacoco plugin ](#chapter-9)</a>###

-	It’s a code coverage plugin.
-	How to use : [Pom Exemple](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/pomExempleJacoco.xml "")
-    In the attached pom files we say to generate reports in the jacoco output folder (destFile, destData).
-	The reports are available in the site folder
-	CoveredRatio indicates the mimimum of covering requested in order to make the build in success. (0.15 = 15%)
-	The "exclude" tag indicates the javaclasses that are excluded from the test coverage (and also from the coveredratio)
-	List of maven goals that helps:

```xml
mvn help:describe -Dplugin=org.jacoco:jacoco-maven-plugin -Ddetail
mvn clean org.jacoco:jacoco-maven-plugin:prepare-agent install -Dmaven.test.failure.ignore=true
```
-	The generated report is like the following:

  <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/jacoco.png" width="500"        height="200" />


###<a id="chapter-10">   [10. JsHint for SublimeText ](#chapter-10)</a>###

-    It can be used as a npm module (via gulp ??) in order to control the code quality. 
-    I have decided to use it as a sublimeText plugin. I can see directly my coding issues!
-    How to install it in sublimetext:
    -	Ctrl shift P: 	package control install package 
    -	Set node path. Ctrl shift P: set node path (in the file update the path)
    
  <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/jsHint.png" />


###<a id="chapter-11">   [11. SonarLint for Eclipse ](#chapter-11)</a>###

-    It’s a codecoverage tool based on jacoco.
-    Via The Eclipse Marketplace, search and install EclEmma Java Code Coverage.
-    As a result, you will be able to check if your code coverage of unit tests is respecting your standards.. And you can still (coverage configurations) exclude wished files from the coverage run):

  <img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/codeQuality/SonarLint.png"  />


###<a id="chapter-12">   [12. References ](#chapter-12)</a>###

-    http://dorightdigital.com/principles/core-code-quality-principles
-   https://blog.goyello.com/2013/01/21/top-9-principles-clean-code/
-   https://blog.goyello.com/2011/10/06/three-pillars-of-unit-tests/
-   http://www.informit.com/articles/article.aspx?p=2223710
-   http://docs.sonarqube.org/display/PLUG/SQALE+Plugin
-   http://www.sqale.org/
-   https://fr.wikipedia.org/wiki/SQALE
-   http://www-igm.univ-mlv.fr/~dr/XPOSE2009/TDD/pagesHTML/PresentationTDD.html
-   http://agiledata.org/essays/tdd.html
-   http://bruno-orsier.developpez.com/tutoriels/TDD/pentaminos/ (for an example)
-   http://www.eclemma.org/jacoco/trunk/doc/


