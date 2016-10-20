# Integration testing

The goal of the lab is to experience how non-trivial is to test a SUT if it is integrated into a complex environment. Our example will be a simple plug-in for the Eclipse platform that presents in a view the numbers of different extensions the files in the current workspace have.

## Trying out the plug-in

The plug-in is available as a standalone jar (see the code repository). 

Start Eclipse 4.6, and import the `hu.mit.bme.filecounter.sut` project, which has a `dist` folder with the plug-in to test.

However, Eclipse does not know about this new plug-in, we have to create a new **target platform** that contains also this plug-in.
