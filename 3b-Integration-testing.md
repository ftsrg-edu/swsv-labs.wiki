# Integration testing

The goal of the lab is to experience how non-trivial is to test a SUT if it is integrated into a complex environment. Our example will be a simple plug-in for the Eclipse platform that presents in a view the numbers of different extensions the files in the current workspace have.

## Trying out the plug-in

The plug-in is available as a standalone jar (see the code repository). 

Start Eclipse 4.6, and import the `hu.mit.bme.filecounter.sut` project, which has a `dist` folder with the plug-in to test.

However, Eclipse does not know about this new plug-in, we have to create a new **target platform** that contains also this plug-in.

### Target Platform
However, Eclipse does not know about this new plug-in, we have to create a new **target platform** that contains also this plug-in.

1. _Window / Preferences / Plug-in Development / Target Platform / Add..._
1. Target definition: select the _Current Target: Copy settings from the current target platform_ options.
1. Target content:
 1. Type _FileCounter Target_ as name.
 1. Locations / Add… / Directory, the path to the folder should be `${workspace_loc}/hu.bme.mit.filecounter.sut/dist` (in this way it will be a relative path).
 1. The preview should display that there is one plug-in in the directory.
1. Select the new target platform as the active one.

### Run-time Eclipse

To try out the plug-in a **new Eclipse instance** has to be started that already contains the plug-in.

1. Create a new _Run configuration_ with the type _Eclipse Application_. In the settings of the run configuration you can see that it will open a new workspace (_Main / Workspace Data_).
1. After starting the Run configuration a new run-time Eclipse instance is started.
1. Create a new, empty project in the workspace, and add a few files to it (their contents do no matter).
1. Show the _Counting files_ view provided by the plug-in under test (_Windows / Show view_). You can observe the main functionality of the plug-in in action.

![Counting files View](images/integration-testing/counting-files-view.png)

## Method to test

The plug-in has a very simple "business logic" (counting the file extensions) and a GUI (showing the Eclipse view).

Our test object is the business logic that has the following API:

```java
public static Hashtable<String, Integer> getFileNumbersByExtension(IProject project)
```

The method gets an Eclipse project as an input and returns a hash table, where each element is an <extension, number> pair.

One test condition could be to check that if there is only one file with a given extension, then the value for this given extension in the hash table returned is 1. 

