We will try out two static analysis tools for verifying source code:
* [FindBugs](http://findbugs.sourceforge.net/)
* [SonarQube](http://www.sonarqube.org/)

# FindBugs

## Getting FindBugs

[FindBugs](http://findbugs.sourceforge.net/) can be used from command line and from a graphical user interface as well, but in this seminar we will use the Eclipse plug-in. This requires an [Eclipse](http://www.eclipse.org/) IDE. To install the FindBugs plug-in, do the following steps.

1. Go to _Help_ / _Install New Software..._.
1. At the top of the window, type _http://findbugs.cs.umd.edu/eclipse/_ into the field _Work with_ and press enter.
1. In the list select FindBugs and proceed with the installation. Restarting Eclipse will be required at the end.

## Importing the sample project

A project called _json.simple_ will serve as our example. Import the project with the following steps.

1. Go to _File_ / _Import_ and select _General_ / _Existing Projects into Workspace_.
1. Instead of selecting the root directory, go to the option _Select archive file_ and browse the file. Press _Finish_ to import the project.

## Running FindBugs

To run FindBugs on a project, right-click on the project name in the package or project explorer window and select _Find Bugs_ / _Find Bugs_. After the process finished switch to _Find Bugs_ perspective under _Window_ / _Perspective_ / _Open Perspective_ / _Other..._. Inspect the errors along with their description and the code. Are these real errors?

## Configuring FindBugs

To configure FindBugs, right-click on the project and go to _Properties_ / _FindBugs_. On the top of the window, project specific settings can be enabled. (These settings will be saved in a _.settings_ file, which can be committed into version control systems and therefore, all developers will work with the same settings.) Set the minimum rank to report to 20. Did FindBugs find any additional errors?

The error markers can be removed from the files by right-clicking on the project and selecting _Find Bugs_ / _Clear Bug Markers_.