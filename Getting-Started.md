This section is for people who want to write code for the Agony Forge Core. If you want to make your own MUD, check out the [Agony Forge Demo](https://github.com/scionaltera/agony-forge-demo) project instead.

To compile Agony Forge Core and install it in your local Maven repository:

1. Make sure you have [OpenJDK 8](https://openjdk.java.net/install/) or later installed.
1. Clone the project from GitHub.
1. Type `./gradlew clean build install` to build the project and run the tests.

After the build has completed you will have the JAR in your local Maven repository, and in your Library project you can include it as a dependency. Please see the dependencies section of `build.gradle` in the [Agony Forge Demo](https://github.com/scionaltera/agony-forge-demo/blob/master/build.gradle) project for an example of how to include the dependency.

If you want to skip the tests for a faster build, run `./gradlew clean build install -x check`.