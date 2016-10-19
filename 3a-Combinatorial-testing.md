# Combinatorial testing

We will try out combinatorial testing by creating a test input set satisfying n-wise coverage.

You can use one of the following tools:
* [ACTS](http://csrc.nist.gov/groups/SNS/acts/index.html): Java program, has a GUI; free, but registration required,
* [PICT](https://github.com/microsoft/pict): C++ program (builds on Windows and -linux), only CLI; open source.

Both tools have detailed user guides.

The method to test is the following:

```java
int calculateEngineInput( GearMode g, bool economyMode, int acceleration )
```

 * the domain of `GearMode` is `{Backward, None, Parking, Drive}`,
 * `acceleration` can have values between 0-3.

We want to test the combinations of the parameters, but do not want to 