#Git   Antoine Bour / Oct 16#

###[1. Concept](#chapter-1)     
###[2. Distributed aspects : DVCS : Distributed Version Control System](#chapter-2)     
###[3. How it works](#chapter-3)     
###[4. git structure and life cycle](#chapter-4)     
###[5. How it works, a first project](#chapter-5)     
###[6. How to access in the LAB](#chapter-6)     
###[7. How to contribute](#chapter-7)     
###[8. Github](#chapter-8)     
###[9. Tools](#chapter-9)     
###[10. Some git commands](#chapter-10)     
###[11. Links](#chapter-11)     

___

###<a id="chapter-1">1. Concept </a>###

- Versioning of source code:
  - Visualize change in history
  - Move to an old version
  - No lost files

###<a id="chapter-2">2. Distributed aspects : DVCS : Distributed Version Control System]</a>###

|Distributed Tools|Centralized Tools|
|---|----|
|Git|	CVS|
|Mercurial	|Subversion (svn)|
|Bazaar	|ClearCase|
|Darcs	|Perforce|
||	VisualSourceSafe|

-
**a. Centralized (1 server, 1 source master):**
  - One valid source is the master
  - Code Conflict (merge)
  - Versioning (What’s in dev, in QA, in prod?)
  - Exemple:
      - Pull down changes that other people have made from the central repo
      - Do your change
      - Commit your change to the central server; other developers can see them.

            <img src="C:/Users/antoine/Desktop/LABTRAINING/ListDocs/git/sharedRepo.png" width="270" height="120" />

-
**b.	Distributed (peer to peer like, no one has the master):**

-	Each source is good (+), no rule to say “this copy is the authoritative one”.
-	Better choice for RBC as working in differents country (+)
-	Possible to use as a centralized repository
-	Who has the latest version (-)
-	Local repository: performance, privacy.
-	Storage if big files (-)
-	Automatical merge(+)
-	No loss of data’s (each repo has the file)
-	In a push, no storing of all files if not necessary. Use of references. (git)
-	Integrity management (SHA-1) (git)
-	The whole project history is in local: performance
-	Offline work.
-	“Files” different main states:
    -    Committed: locally stored in repo	
    -   	Modified:    locally modified but not committed yet.
    -    Staged:        modified file marks as “to commit” in a next commit snapshot.

-
**c.	File referencment in git (delta storage), based on pointer references**

![](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/git/pointer.png)

-
**c.	Git vs SVN**


|SVN|	Git|
|---|----|
|Checkout only of the latest version|	All repo are downloaded (faster)|
|Work directly on remote repository	|Offline work possible|
|1 config file per directory (.svn)|	Following of file renaming/deleting|
|Easier	|Local repository first|
|Less CLI possibilities	|Only 1 .git file for the whole project|
|More GUI tools and they are better as Git GUI tools	|Hashcode for file integrity|
||	Branch management|
||	CLI more evoluated|
||	git can work on svn|
||	Better Merge Management|



###<a id="chapter-3">3. How it works]</a>###

Suppose that we make a commit:
Git store an object name “commit” {pointer to the indexed snapshot, name of author, comment, pointer to parent(s) commit}

**Example:**

First commit in my project with 3 files:
<img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/git/commit.png" width="450" height="250" />

_New commit? New pointer to last commit…_

A git branch is only a file containing the characters of the SHA-1 fingerprint of the pointer. Not the whole project is taken in consideration.

###<a id="chapter-4">4. git structure and life cycle]</a>###   

<img src="https://github.com/LearningRbcRegistry/WikiPictures/blob/master/git/structure.png" width="450" height="250" />

###<a id="chapter-5">5. How it works, a first project]</a>###   


<table>
<tr>
    <td>Command</td>
    <td>description</td>
</tr>
<tr>
    <td>git init</td>
    <td>In the project directory. It creates the initial configuration of the project. A local     repository is created. (.git folder)</td>
</tr>
<tr>
    <td>.gitignore file</td>
    <td>File that contains references that have to be ignored when using git commands to push files in staging./target/: to exclude build files.</td>
</tr>
<tr>
    <td>git add *</td>
    <td>Add the wished file(s)content of my project in staging<br>. for all files, -f to force all files</td>
</tr>
<tr>
    <td>Git status</td>
    <td>What is in staging area</td>
</tr>
<tr>
    <td>Git add test.txt</td>
    <td>Put test.txt in staging</td>
</tr>
<tr>
    <td>Git reset HEAD test.txt</td>
    <td>Remove test.txt from staging</td>
</tr>
<tr>
    <td>git commit –m “comment</td>
    <td>Commit the staging area </td>
</tr>
<tr>
    <td>git push origin <url git repo><br>
    -u in order to remember the parameter in the next push.
</td>
    <td>SSH key has to be configured if repo is an ssh URL.<br>
        git user and name is asked on first remote push.<br>
        Considering that the repository is created in GitHub, it tells git where to put the         commit.<br>
Origin is the master branch (default one)<br>
A Real push of the committed content is done.
</td>
</tr>
  <tr>
    <td colspan="2">Now I need to work on another branch.. We have a P2 Incident</td>
  </tr>
<tr>
    <td>git push origin testBranch</td>
    <td>We have created a testBranch in remote with the same project content</td>
</tr>
<tr>
    <td>git init</td>
    <td>In a new folder (because At this knowledge level I do not trust the pointer of git) that is outside the initial project, get the project</td>
</tr>  
<tr>
  <td>Git remote add origin <repo url></td>
  <td>Setup to the testBranch url</td>
</tr>  
<tr>
    <td>Git pull origin testBranch</td>
    <td>Download of the project</td>
</tr>  
<tr>
    <td colspan="2">Modify the pom artifactId to work on the branched project.</td>
</tr>  
</table>

An easy interactive tutorial is available [here](https://try.github.io/levels/1/challenges/1 "tt").


###<a id="chapter-6">6. How to access in the LAB</a>###    

You need to see the projects in git. Github accesses are based on [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol "").

-	Via the [VDI](https://ctxwiint.fg.rbc.com/Citrix/VDINAT/site/default.aspx "")
-	Go to desktops
-	Click on “myDesktop – RBC I&TS”
-	With Chrome, open the browser, go to [http://rbcnet.fg.rbc.com/index.page](http://rbcnet.fg.rbc.com/index.page "")
-	Go to selve Serve -> myMarketPlace
-	Click on “Access”
-	Click on “Employee Access –Data, Hardware,Remote and Full Listing of Access
-	Click on “Add user to group”
-	Ask for **APP_TIV0_U0R0_REG**, comment your request and click on “order now”

In the lab, they use git with SSH. Follow this documentation: <span style="color:red"> ???? </style>

In a git local install, you can have the following issue:
git config –list points to a unwished folder. In order to know which git file is containing this path:  	git config --list --show-origin


###<a id="chapter-7">7. How to contribute</a>###

[Here is how it generally works:](https://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project "")

-	Create a topic branch from master.
-	Make some commits to improve the project.
-	Push this branch to your GitHub project.
-	Open a Pull Request on GitHub.
-	Discuss, and optionally continue committing.
-	The project owner merges or closes the Pull Request.


###<a id="chapter-8">8. Github</a>###   

-	Functionalities

    On github you can create repositories, branch, make a commit, create forks and open/merge pull requests


###<a id="chapter-9">9. [Tools](https://git-scm.com/downloads/guis "")</a>###   

-    Gitk: in order to see history of git usage.
-    Git gui called by CLI,allows to split easily the commit
-    Github (for windows or Mac) (interessant to see how pull request works on existing projects)

[Tools](https://git-scm.com/downloads/guis "")


###<a id="chapter-10">10. Some git commands]</a>###   

|Git command|description|
|---|----|
|git config – list|	Check the git settings|
|git help|	Help!|
|git init|	Created my own repository in local environment|
|git add “testfile.txt” git add “*.txt” |	Add testFile.txt to the staging, the staging is what is going to be committed <br>Add all *.txt file that have been updated|
|git commit –m “comment”|	Commit in local repo of “testFile.txt” with a comment|
|git show <commit-hash>|	Check what are the changes of a specific commit|
|git log|	Keep trace of our activity|
|git remote add origin repo_url.git|	Add a remote repository named origin|
|git push –u origin master|	Tell git where to put our commit once ready. Here the origin repository on master branch (default branch) <br><br>Create the branch if not exist <br><br>-u in order to tell git to remember the parameter for the next git push<br>Real push is done.<br>
|git pull origin master|	Check in repo if changes has been done <br> Pull the down (retrieve them)|
|git diff HEAD|	What is different in local from our last commit.. HEAD refer to the most recent commit|
|git diff –staged|	Difference between local and staging|
|git reset “file.txt”|	Remove file.txt from staging (-- : indicates that after that there is no more git options)|
|git checkout – file.txt|	Retrieve the distant file |
|git checkout <commit-hash>|	Bring the state of repository to the commit-hash state|
|git reset (--hard) <commit-hash>|	Retrieve the state of your project just after your last commit|
|git branch branch_name|	Create a new local branch|
|git branch|	Indicates my local branches|
|git rm ‘*.txt’|	Remove the txt files from local disk|
|git checkout master|	Go back to master branch|
|git merge otherBranch|	Merge other Branch in my current branch (the master in this case)|
|git branch –d branchname|	Delete the branch branch name|
|git branch –decorate|	Branch tree|
|git log – current branch|	What does exists on branch|
|git ls-remote|	List remote branch|
|git stash apply|	Temporarily put aside current work|
|git stash drop|	Retrieve original work|
|git blame	|See who was the last one to tach each line in the given file|


###<a id="chapter-11">11. Links]</a>###

-    https://git-eim.fg.rbc.com/u0r0-DevOps/developer-docs/blob/master/gitdoc/github.md
-    https://git-eim.fg.rbc.com/u0r0-DevOps/developer-docs/blob/master/ARTIFACT_MANAGEMENT.md
-    https://git-eim.fg.rbc.com/u0r0-REG/registry-wiki/wiki/Nexus-migration
-    https://git-eim.fg.rbc.com/u0r0-REG/registry-wiki/wiki/GIT-Workshop
-    https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf
-    https://git-eim.fg.rbc.com/settings/keys
-    https://openclassrooms.com/courses/gerez-vos-codes-source-avec-git
-    https://git-scm.com/book/en/v2/Getting-Started-Git-Basics
-    http://programmers.stackexchange.com/questions/315252/why-does-everyone-use-git-in-a-centralized-manner
-     http://blogs.atlassian.com/2012/02/version-control-centralized-dvcs/
- https://git-scm.com/book/fr/v1/Git-distribu%C3%A9-D%C3%A9veloppements-distribu%C3%A9s
- http://blog.octo.com/introduction-a-la-gestion-de-version-distribuee/
- http://amine.benkirane.over-blog.com/2012/02/les-avantages-et-inconv%C3%A9nients-des-outils-de-gestion-de-version-distribu%C3%A9s-dvcs
- http://fr.slideshare.net/neuros/git-vs-svn-16274971
- https://git-scm.com/book/en/v2 / https://git-scm.com/book/fr/v2
- http://nvie.com/posts/a-successful-git-branching-model/

