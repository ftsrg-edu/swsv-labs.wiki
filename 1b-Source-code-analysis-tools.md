We will try out two static analysis tools for verifying source code:
* [FindBugs](http://findbugs.sourceforge.net/)
* [SonarQube](http://www.sonarqube.org/)

# FindBugs

## Getting FindBugs

[FindBugs](http://findbugs.sourceforge.net/) can be used from command line and from a graphical user interface as well, but in this lab we will use the Eclipse plug-in. This requires an [Eclipse](http://www.eclipse.org/) IDE. To install the FindBugs plug-in, do the following steps.

1. Go to _Help_ / _Install New Software..._.
1. At the top of the window, type _http://findbugs.cs.umd.edu/eclipse/_ into the field _Work with_ and press enter.
1. In the list select FindBugs and proceed with the installation. Restarting Eclipse will be required at the end.

## Importing a project

A project called [json.simple](https://github.com/fangyidong/json-simple) will serve as our example on the lab but you can also use your own projects. Import the project with the following steps.

1. Go to _File_ / _Import_ and select _General_ / _Existing Projects into Workspace_.
1. Instead of selecting the root directory, go to the option _Select archive file_ and browse the file. Press _Finish_ to import the project.

## Running FindBugs

To run FindBugs on a project, right-click on the project name in the package or project explorer window and select _Find Bugs_ / _Find Bugs_. After the process finished switch to _Find Bugs_ perspective (Figure 1) under _Window_ / _Perspective_ / _Open Perspective_ / _Other..._. Inspect the errors along with their description and the code. Are these real errors?

![FindBugs perspective](images/sourceanalysis/findbugs.png)

Figure 1: FindBugs perspective.

**Check: create a screenshot showing the project structure with the number of bugs next to each file. Pick an interesting error and take a screenshot of that too.**

## Configuring FindBugs

To configure FindBugs, right-click on the project and go to _Properties_ / _FindBugs_ (Figure 2). On the top of the window, project specific settings can be enabled. (These settings will be saved in a _.settings_ file, which can be committed into version control systems and therefore, all developers will work with the same settings.) Set the minimum rank to report to 20. Did FindBugs find any additional errors?

![FindBugs configuration](images/sourceanalysis/findbugs_config.png)

Figure 2: FindBugs configuration.

**Check: create a screenshot showing the project structure with the number of bugs next to each file with the new configuration.**

The error markers can be removed from the files by right-clicking on the project and selecting _Find Bugs_ / _Clear Bug Markers_.

# SonarQube

## Getting SonarQube

1. Download SonarQube from [here](http://www.sonarqube.org/downloads/).
1. Extract the downloaded archive file to some location.
1. In order to do static analysis, SonarQube Scanner also has to be downloaded from [here](http://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner) and extracted to some location.

## Running SonarQube

In order to run static analysis, a configuration file with the name _sonar-project.properties_ is required in the root directory of the project. For the _json.simple_ example, put the following content in the file. If you work on your own project, replace the required fields.

	# Required metadata
	sonar.projectKey=org.json.simple
	sonar.projectName=json.simple
	sonar.projectVersion=1.0

	# Comma-separated paths to directories with sources (required)
	sonar.sources=src

	# Language
	sonar.language=java

	# Encoding of the source files
	sonar.sourceEncoding=UTF-8

1. Go to the folder where SonarQube is extracted and go under _bin_. Select the folder corresponding to your OS and inside that folder and run _sonar.sh_ (Linux / Mac) or _StartSonar.bat_ (Win).
1. Open a new terminal window and go to the root folder of the project (where _sonar-project.properties_ is located). Run _sonar-scanner_ (Linux) or _sonar_scanner.bat_ from the _bin_ folder of SonarQube Scanner.
1. Open [http://localhost:9000/](http://localhost:9000/) in a browser to go to the SonarQube dashboard (Figure 3).

![SonarQube dashboard](images/sourceanalysis/sonarqube.png)

Figure 3: SonarQube dashboard.

## Inspecting the results

Click on the name of the project and inspect the results.

1. On the homepage of the project you can see a summary of the bugs, vulnerabilities, code smells and duplications. Clicking on the numbers take you to the details.
1. On the _Issues_ page you can see and filter the bugs, vulnerabilities and code smells.
1. On the _Measures_ page you can see different metrics about the project along with estimated efforts.

**Check: create a screenshot of the homepage, the issues page and the measures page. Pick an interesting bug and take a screenshot of that too.**