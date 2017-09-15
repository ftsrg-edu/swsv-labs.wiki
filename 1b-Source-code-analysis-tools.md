**Prerequisites**:
* [FindBugs](http://findbugs.sourceforge.net/) Eclipse plug-in
* [SonarQube](http://www.sonarqube.org/) 6.5

Goal: We will try out two static analysis tools for verifying source code.

# FindBugs

## Getting FindBugs

FindBugs is a simple tool that concentrates on finding problems that matter without many false positives. It has not been updated recently, but it still works well, that is why we recommend.

[FindBugs](http://findbugs.sourceforge.net/) can be used from command line and from a graphical user interface as well, but in this lab we will use the Eclipse plug-in. This requires an [Eclipse](http://www.eclipse.org/) IDE. To install the FindBugs plug-in, do the following steps.

1. Go to _Help_ / _Install New Software..._.
1. At the top of the window, type _http://findbugs.cs.umd.edu/eclipse/_ into the field _Work with_ and press enter.
1. In the list select FindBugs and proceed with the installation. Restarting Eclipse will be required at the end.

## Importing a project

A project called [json.simple](https://github.com/fangyidong/json-simple) will serve as our example on the lab but you can also use your own projects. Import the project with the following steps.

1. Go to _File_ / _Import_ and select _General_ / _Existing Projects into Workspace_.
1. Instead of selecting the root directory, go to the option _Select archive file_ and browse the file. Press _Finish_ to import the project.

## Running FindBugs

1. To run FindBugs on a project, right-click on the project name in the package or project explorer window and select _Find Bugs_ / _Find Bugs_.
1. After the process finished switch to _Find Bugs_ perspective (Figure 1) under _Window_ / _Perspective_ / _Open Perspective_ / _Other..._.
1. Inspect the errors along with their description and the code. Are these real errors?

![FindBugs perspective](images/sourceanalysis/findbugs.png)

Figure 1: FindBugs perspective.

**CHECK: create a screenshot showing the project structure with the number of bugs next to each file.**

See: [Bug Descriptions](http://findbugs.sourceforge.net/bugDescriptions.html) for a list of bugs that can be detected by FindBugs.

## Configuring FindBugs

To configure FindBugs, right-click on the project and go to _Properties_ / _FindBugs_ (Figure 2). On the top of the window, project specific settings can be enabled. (These settings will be saved in a _.settings_ file, which can be committed into version control systems and therefore, all developers will work with the same settings.) Set the minimum rank to report to 20. Did FindBugs find any additional errors?

![FindBugs configuration](images/sourceanalysis/findbugs_config.png)

Figure 2: FindBugs configuration.

**CHECK: create a screenshot showing the project structure with the number of bugs next to each file with the new configuration. Pick an interesting error and take a screenshot of that too.**

The error markers can be removed from the files by right-clicking on the project and selecting _Find Bugs_ / _Clear Bug Markers_.

# SonarQube

SonarQube is a quality management platform incorporating several functions. It runs different scanners performing code analysis, a database to store results and a web dashboard to view the results.

See: [SonarQube Architecture and Integration](http://docs.sonarqube.org/display/SONAR/Architecture+and+Integration)

## Getting SonarQube

1. Download SonarQube from [here](http://www.sonarqube.org/downloads/).
1. Extract the downloaded archive file to some location.

## Starting SonarQube

1. Go to the folder where SonarQube is extracted and go under _bin_.
1. Select the folder corresponding to your OS and inside that folder and run `./sonar.sh console` (Linux / Mac) or `StartSonar.bat` (Win). 
 1. On Linux you can use the `uname -a` command to find out whether you are running a 32-bit or 64-bit kernel.
 1. On Linux pay attention that the actual folder (.) is not in the path, therefore the command has to be prefixed with `./` as above.
1. It takes time to start all three components of SonarQube Server (Compute engine, Search server, Web server), wait until you see all these three lines in the log:

  ```
  jvm 1    | 2016.09.21 17:38:03 INFO  app[o.s.p.m.Monitor] Process[es] is up
  ...
  jvm 1    | 2016.09.21 17:38:45 INFO  app[o.s.p.m.Monitor] Process[web] is up
  ...
  jvm 1    | 2016.09.21 17:38:59 INFO  app[o.s.p.m.Monitor] Process[ce] is up
  ```

1. Open [http://localhost:9000/](http://localhost:9000/) in a browser to see the (currently empty) SonarQube dashboard.
1. You can log in with the default _admin / admin_ credential to configure settings (but it we won't need it for the current exercises).

## Running SonarQube from command line

1. In order to run static analysis from the command line, SonarQube Scanner also has to be downloaded from [here](http://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner) and extracted to some location.

1. Create a configuration file with the name _sonar-project.properties_ in the **root directory of the project to analyze**. For the _json.simple_ example, put the following content in the file. If you work on your own project, replace the required fields.

  ```
  # Required metadata
  sonar.projectKey=com.googlecode.json-simple
  sonar.projectName=JSON.simple
  sonar.projectVersion=1.1.1

  # Comma-separated paths to directories with sources (required)
  sonar.sources=src

  # Language
  sonar.language=java

  # Encoding of the source files
  sonar.sourceEncoding=UTF-8
  ```

1. Open a new terminal window and go to the root folder of the project (where _sonar-project.properties_ is located). Call  `sonar-scanner` (Linux) or `sonar_scanner.bat` (Windows) from the _bin_ folder of SonarQube Scanner using its _full path_.
1. Open [http://localhost:9000/](http://localhost:9000/) in a browser to go to the SonarQube dashboard (Figure 3).

![SonarQube dashboard](images/sourceanalysis/sonarqube.png)

Figure 3: SonarQube dashboard.

## Inspecting the results

Click on the name of the project and inspect the results.

1. On the homepage of the project you can see a summary of the bugs, vulnerabilities, code smells and duplications. Clicking on the numbers take you to the details.
1. On the _Issues_ page you can see and filter the bugs, vulnerabilities and code smells.
1. On the _Measures_ page you can see different metrics about the project along with estimated efforts.

**CHECK: create a screenshot of the project's homepage. Pick an interesting bug and take a screenshot of that too.**

## Running SonarQube from Maven

SonarQube analysis can be easily integtrated into a Maven build.

1. Open the _pom.xml_ of the json.simple project and understand it contents. Use the Maven documentation to identify a setting you are not familiar with.
1. Build the project and run its tests

  ```
  mvn test
  ```

1. For running a default SonarQube analysis there is no need to add anything to the pom.xml, just execute the _sonar:sonar_ goal.

  ```
  mvn sonar:sonar
  ```

1. View the results on the SonarQube dashboard.

**CHECK: create a screenshot from the command line output of the scan started from Maven.**

The code analysis can be customized with additional parameters.

See: [Analyzing with SonarQube Scanner for Maven](http://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Maven) and [Analysis Parameters](http://docs.sonarqube.org/display/SONAR/Analysis+Parameters).
