## Overview
- [**Check Gradle Version**]()


## Check Gradle Version
Before configuring `build.gradle` file, you need to check the version of Gradle and make sure the version is > 4.0. Because we need to apply a Gradle plugin called `spring-boot-gradle-plugin` to all the sub-projects, that plugin needs the Gradle version is > 4.0.
For checking the gradle version, you can use the following command:
```
gradle -v
```