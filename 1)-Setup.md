## [Setup JDA](https://github.com/DV8FromTheWorld/JDA/wiki/2%29-Setup)
## Setup BreadBot-Framework
Then add this to the `build.gradle` under dependencies.
```gradle
dependencies {
    ...
    compile "com.github.breadmoirai:breadbot-framework:VERSION"
}
```
If you are using maven, add this to your `pom.xml`
```xml
<dependencies>
  ...
  <dependency>
    <groupId>com.github.breadmoirai</groupId>
    <artifactId>breadbot-framework</artifactId>
    <version>VERSION</version>
    <type>pom</type>
  </dependency>
</dependencies>
```
> Replace `VERSION` with the version shown here  [ ![bintrayImage][] ][bintrayLink] 
```
