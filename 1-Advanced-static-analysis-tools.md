# Preparation

If you are working on the virtual machine in the lab, all tools are prepared in the `/home/cloud/tools` directory and you can **skip this preparation step**. Otherwise, if you are working on your own computer, you have to download and install [Infer](http://fbinfer.com/docs/getting-started) and [CPAchecker](https://cpachecker.sosy-lab.org/download.php). *Note, that Infer has binaries for OS X and Linux, whereas CPAchecker has binares for Linux and Windows.*

# Infer

Infer can be run in different ways depending on the build system of your project. For more information, take a quick look at the [workflow section of the documentation](http://fbinfer.com/docs/infer-workflow).

## Simple example

If you are only analyzing a few files (without a project) Infer can be executed based on the `javac` command.

* Try Infer on the simple example files located in the [Java examples folder of the Infer repository](https://github.com/facebook/infer/tree/master/examples/java_hello)!  
  `infer run -- javac Hello.java Pointers.java Resources.java`  
  _Remark: by default, you have to type the full path to the `infer` binary (`~/tools/infer/bin/infer` on the VM). Alternatively you can [add the bin folder to the PATH](https://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path) or [create an alias](https://alvinalexander.com/blog/post/linux-unix/create-aliases/)._
* The results of the analysis are displayed in the console and also in the file `infer-out/bugs.txt`. Examine the results!

## Algorithms project

Infer supports various build systems, including Maven ([see full list](http://fbinfer.com/docs/analyzing-apps-or-projects)).
* Clone the Algorithms project located on [GitHub](https://github.com/pedrovgs/Algorithms)!
* The configuration of the project is a bit outdated, add the following to the `pom.xml`:

```
<properties>
    <maven.compiler.target>1.8</maven.compiler.target>
    <maven.compiler.source>1.8</maven.compiler.source>
</properties>
```

* Check if the project can be compiled with `mvn compile`!
* Make sure that the project is clean (`mvn clean`) before running Infer!
* Run Infer by `infer run -- mvn compile`! Note, that for the first run, it might take some minutes.
* Examine the results! As of the commit [9ae21a5](https://github.com/pedrovgs/Algorithms/commit/9ae21a5c070c9a97e05ef56b2d1f6d764b609f9e) there should be 5 bugs found, but the project might have changed since then.
  * Classify the bugs found! Are there any false alarms? If yes, was it trivial to detect that it is a false alarm?
  * Are there any potential bugs?
  * **CHECK:** Create a screenshot of the list of bugs. Write next to each bug whether it is a false alarm or a pontential bug. *Hint: you can open the `infer-out/bugs.txt` file and write below/above each bug.*
  * If there are potential bugs, fix one of them! Run Infer again and examine the results!
  
## TripleGeo project
* Clone the TripleGeo project located on [GitHub](https://github.com/GeoKnow/TripleGeo)!
* This project uses Ant as a build system. First, create a `build` directory at the root of the project!
* Check if the project can be compiled with `ant compile`!
* Make sure that the project is clean (`ant clean`) before running Infer!
* Run Infer by `infer run -- ant compile`! Note, that for the first run, it might take some minutes.
* Examine the results! As of the commit [69c80e9](https://github.com/GeoKnow/TripleGeo/commit/69c80e9e839eca3740a545c8241da7cfa84cf64e) there should be 3 bugs found, but the project might have changed since then.
  * Classify the bugs found! Are there any false alarms? If yes, was it trivial to detect that it is a false alarm?
  * Are there any potential bugs?
  * **CHECK:** Create a screenshot of the list of bugs. Write next to each bug whether it is a false alarm or a pontential bug.
  * *Optional: fix one of the bugs and run Infer again!*
  
# CPAchecker

* The commands for CPAchecker should be executed from its own directory (`/home/cloud/tools/cpa/` on the VM).
* Run CPAchecker on the example program by `scripts/cpa.sh -config config/default.properties -spec config/specification/default.spc doc/examples/example.c`! This will run CPAchecker in the default configuration.
* The result of verification appears on the console and additional files are generated in the `./output` folder. Examine the results, starting with the html file (`Report.html` or `Counterexample.html` depending on the result)!
  * The CFA (Control Flow Automata) tab contains the graphical representation of the program.
  * The ARG tab contains the abstract reachability graph, which represents the possible states of the program.
  * The Source tab shows the original code.
* Introduce an error in the program, e.g., by replacing `a = 0` with `a = 5` in the initialization!
* Run CPAchecker again! Make sure to remove the `./output` folder first.
* Examine the result again! CPAchecker should highlight the counterexample in the Control Flow Automata.
* **CHECK:** Create a screenshot of the modified program and the counterexample on the CFA tab.