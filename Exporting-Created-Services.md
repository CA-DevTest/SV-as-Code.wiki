### Exporting Created Services

After you have created your custom service, you can export the executed HTTP requests from that service and the responses in to text files. These text files are created in a Request-Response (RR) pairs format and can be imported into DevTest to create a Virtual Service.

To enable the export feature, it is required to set the system property `svcode.export` with the value of the target folder that will contain the files. You can set the property from java code in the desired method or in `@Before` or `@BeforeClass` methods.

It is also possible to add this property to gradle or maven execution command line.

Gradle:
```
gradle -Dsvcode.export=/home/user/export test
```
Maven:
```
mvn test -Dsvcode.export=/home/user/export test
```
<br>

**For a complete example see:**
[ExportExample](https://github.com/CA-DevTest/SV-as-Code/blob/master/svcode-examples/src/test/java/com/ca/svcode/example/ExportExample.java)