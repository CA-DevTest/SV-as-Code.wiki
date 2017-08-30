CA Service Virtualization as Code is available on Maven repository or for installation from GitHub. You can clone the example project or download the product directly from the SV as Code GitHub page.

## 1. Configure Your Project

Choose from one of the setup options below to configure SV as Code:


### Maven Setup

To add SV as Code product dependency to your Maven project follow these steps:
1. Modify your `pom.xml` by adding the CA repository:
```xml
<repositories>
  <!-- your other repositories -->
  <repository>
    <id>bintray-ca-sv</id>
    <name>bintray-ca</name>
    <url>http://ca.bintray.com/sv</url>
  </repository>
</repositories>
```
2. Add the SV as Code product dependency:
```xml
<dependency>
  <groupId>com.ca.svcode</groupId>
  <artifactId>svcode-dist-jar</artifactId>
  <version>1.1.0</version>
</dependency>
```
### Gradle Setup
To add SV as Code product dependency to your Gradle project follow these steps:
1. Modify your `build.gradle` by adding the CA repository:
```groovy
repositories {
  maven {
    url "http://ca.bintray.com/sv"
  }
}
```
2. Add the SV as Code product dependency:
```groovy
dependencies {
  compile 'com.ca.svcode:svcode-dist-jar:1.1.0'
}
```

### Manual Setup

1. Access the following URL: <https://github.com/CA-DevTest/SV-as-Code>.

   This opens the SV as Code project page in GitHub.

2. Click Release.

![getting started1](https://github.com/CA-DevTest/SV-as-Code/blob/master/wiki/images/gettingstarted_image.jpg)


3. Download the zip file for the latest release.
   You can also clone the project by clicking Clone or download on the main page.
4. Extract the downloaded sv_as_code_<version>.zip file.
5. Add the .jar files in the lib directory as dependencies to your project classpath.
6. Add the svcode-*.jar files to your project classpath.

## 2. Ready To Go
1. Add the following imports to your jUnit test class:

       import static com.ca.svcode.protocols.http.fluent.HttpFluentInterface.*; 
       import com.ca.svcode.engine.junit4.VirtualServerRule;
1. Create a jUnit Rule and a test method with the specification of a new virtualized service.
```java
@Rule
public VirtualServerRule vs = new VirtualServerRule();

@Test
public void testBasicExample() throws IOException {
   forGet("http://customUrl:8542/test/url").doReturn(
       okMessage()
           .withStringBody("Success")
   );
}
```

## More Information:
For more code examples, see [Code Library](https://github.com/CA-DevTest/SV-as-Code/wiki/Overview)

For API documentation, see [Javadoc](https://ca-devtest.github.io/SV-as-Code/javadoc/)

> For more information, to share ideas, or to raise issues, see the CA Service Virtualization/DevTest community page at the following URL:
https://communities.ca.com/community/ca-devtest-community

