Basic requirements for working with the library

## Requirements
 * Paper API 1.14+

Once all requirements have been met, you must add the dependency to Maven

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.xflyiwnl</groupId>
    <artifactId>ColorfulGUI</artifactId>
    <version>v2.0</version>
</dependency>
```

now register the ColorfulGUI class.

```java
ColorfulGUI colorfulGUI = new ColorfulGUI(yourMainClass);
```
it is recommended to declare it at plugin startup, in onEnable and get it from your main class