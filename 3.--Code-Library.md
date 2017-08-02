
This page contains examples of common use cases for SV as Code. These examples provide a virtualized service on <http://www.ca.com/portfolio>, which currently does not exist. Each use case includes information specific to that use case and sample code.

************************************************************************************************************************

[HTTP GET & POST](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#http-get--post)
* [GET METHOD](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#get-method)
* [POST METHOD](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library/#post-method)


[JSON](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#json)
* [Use JSON in Virtualized Response](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#use-json-in-virtualized-response)
* [Use JSONPath](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#use-jsonpath)

[Matching](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#matching)
* [Advanced Matching for Request](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#advanced-matching-for-request)

[URL Parameters](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#url-parameters)

[Complex Assertions](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#complex-assertions)
* [Verification of Invocation Count](https://github.com/CA-DevTest/SV-as-Code/wiki/3.--Code-Library#verification-of-invocation-count)

************************************************************************************************************************

<br>

## HTTP GET & POST

### GET METHOD

This service is configured to respond to GET requests that are defined using the forGet(String url) method) with the following:

* **Custom status code**  
    Defined by the CUSTOM_STATUS_CODE variable.  
    **Value**: 258 in this example

* **Predefined String response body**  
    Defined by the RESPONSE_BODY_GET variable
<br>

**Create GET request**:
```java
private static final String URL = "http://www.ca.com/portfolio";
 
private static String RESPONSE_BODY_GET = "Response body from virtualized service.";
private static int CUSTOM_STATUS_CODE = 258;
 
@Rule
public VirtualServerRule vs = new VirtualServerRule();
 
@Test
public void testSimpleHttpGetWithResponseCodeAndStringBody() throws IOException {
  forGet(URL).doReturn(
      aMessage(CUSTOM_STATUS_CODE)
          .withStringBody(RESPONSE_BODY)
  );
 
  HttpGet httpGet = new HttpGet(URL);
  HttpClient httpClient = HttpClientBuilder.create().build();
  HttpResponse httpResponse = httpClient.execute(httpGet);
 
  assertEquals(CUSTOM_STATUS_CODE, httpResponse.getStatusLine().getStatusCode());
 
  BufferedReader in = new BufferedReader(
      new InputStreamReader(httpResponse.getEntity().getContent()));
  String inputLine;
  StringBuffer response = new StringBuffer();
 
  while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
  }
  in.close();
 
  assertEquals(response.toString(), RESPONSE_BODY);
}
```
<br>

### POST METHOD

This service is configured to respond to POST requests as defined using the forPost(String url) method. This message has the following arguments:

* **Predefined String response body**  
    Defined by RESPONSE_BODY_POST variable.  
    **Note:** This variable includes two parameters which will be replaced by the following post request arguments in the 
    response:  
    * {{argument.id}}  
      **Value**: 5
    * {{argument.filter}}  
      **Value**: ALL
<br>

**Create POST request**:

```java
private static final String URL = "http://www.ca.com/portfolio";
 
private static String RESPONSE_BODY_POST =
    "Response for id {{argument.id}} with configured filter for {{argument.filter}}.";
private static int CUSTOM_STATUS_CODE = 258;
 
@Rule
public VirtualServerRule vs = new VirtualServerRule();
 
 
@Test
public void testSimpleHttpPost() throws IOException {
  forPost(URL).doReturn(
      okMessage()
          .withStringBody(RESPONSE_BODY_POST)
      .withContentType(HttpConstants.PLAIN_TEXT)
  );
 
  HttpPost httpPost = new HttpPost(URL);
  List parameters = new ArrayList(2);
  parameters.add(new BasicNameValuePair("id", "5"));
  parameters.add(new BasicNameValuePair("filter", "ALL"));
  httpPost.setEntity(new UrlEncodedFormEntity(parameters));
 
  HttpClient httpClient = HttpClientBuilder.create().build();
 
  HttpResponse httpResponse = httpClient.execute(httpPost);
 
  BufferedReader in = new BufferedReader(
      new InputStreamReader(httpResponse.getEntity().getContent()));
  String inputLine;
  StringBuffer response = new StringBuffer();
 
  while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
  }
  in.close();
 
  assertTrue(response.toString().contains("Response for id 5"));
  assertTrue(response.toString().contains("filter for ALL."));
 
}
```

**Complete Test for Simple GET and POST**

<details> 
  <summary> Click here to show complete test class </summary>

******************************************************************************
 Copyright (c) 2017 CA.  All rights reserved.

 This software and all information contained therein is confidential and
 proprietary and shall not be duplicated, used, disclosed or disseminated
 in any way except as authorized by the applicable license agreement,
 without the express written permission of CA. All authorized reproductions
 must be marked with this language.
 
 EXCEPT AS SET FORTH IN THE APPLICABLE LICENSE AGREEMENT, TO THE EXTENT  
 PERMITTED BY APPLICABLE LAW, CA PROVIDES THIS SOFTWARE WITHOUT  
 WARRANTY OF ANY KIND, INCLUDING WITHOUT LIMITATION, ANY IMPLIED  
 WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE. IN  
 NO EVENT WILL CA BE LIABLE TO THE END USER OR ANY THIRD PARTY FOR ANY  
 LOSS OR DAMAGE, DIRECT OR INDIRECT, FROM THE USE OF THIS SOFTWARE,  
 INCLUDING WITHOUT LIMITATION, LOST PROFITS, BUSINESS INTERRUPTION,  
 GOODWILL, OR LOST DATA, EVEN IF CA IS EXPRESSLY ADVISED OF SUCH LOSS OR  
 DAMAGE.
 
 ******************************************************************************
 ```java
package com.ca.svcode.dist.examples;
 
import static com.ca.svcode.protocols.http.fluent.HttpFluentInterface.aMessage;
import static com.ca.svcode.protocols.http.fluent.HttpFluentInterface.forGet;
import static com.ca.svcode.protocols.http.fluent.HttpFluentInterface.forPost;
import static com.ca.svcode.protocols.http.fluent.HttpFluentInterface.okMessage;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertTrue;
 
import com.ca.svcode.engine.junit4.VirtualServerRule;
import com.ca.svcode.protocols.http.HttpConstants;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;
import java.util.List;
import org.apache.http.HttpResponse;
import org.apache.http.NameValuePair;
import org.apache.http.client.HttpClient;
import org.apache.http.client.entity.UrlEncodedFormEntity;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.impl.client.HttpClientBuilder;
import org.apache.http.message.BasicNameValuePair;
import org.junit.Rule;
import org.junit.Test;
 
/**
 * Simple tests for GET and POST.
 *
 * @author lanal04
 */
public class SimpleHttpExample {
 
  private static final String URL = "http://www.ca.com/portfolio";
 
  private static String RESPONSE_BODY_GET = "Response body from virtualized service.";
  private static String RESPONSE_BODY_POST =
      "Response for id {{argument.id}} with configured filter for {{argument.filter}}.";
  private static int CUSTOM_STATUS_CODE = 258;
 
  @Rule
  public VirtualServerRule vs = new VirtualServerRule();
 
  @Test
  public void testSimpleHttpGetWithResponseCodeAndStringBody() throws IOException {
    forGet(URL).doReturn(
        aMessage(CUSTOM_STATUS_CODE)
            .withStringBody(RESPONSE_BODY_GET)
    );
 
    HttpGet httpGet = new HttpGet(URL);
    HttpClient httpClient = HttpClientBuilder.create().build();
    HttpResponse httpResponse = httpClient.execute(httpGet);
 
    assertEquals(CUSTOM_STATUS_CODE, httpResponse.getStatusLine().getStatusCode());
 
    BufferedReader in = new BufferedReader(
        new InputStreamReader(httpResponse.getEntity().getContent()));
    String inputLine;
    StringBuffer response = new StringBuffer();
 
    while ((inputLine = in.readLine()) != null) {
      response.append(inputLine);
    }
    in.close();
 
    assertEquals(response.toString(), RESPONSE_BODY_GET);
  }
 
  @Test
  public void testSimpleHttpPost() throws IOException {
    forPost(URL).doReturn(
        okMessage()
            .withStringBody(RESPONSE_BODY_POST)
            .withContentType(HttpConstants.PLAIN_TEXT)
    );
 
    HttpPost httpPost = new HttpPost(URL);
    List parameters = new ArrayList(2);
    parameters.add(new BasicNameValuePair("id", "5"));
    parameters.add(new BasicNameValuePair("filter", "ALL"));
    httpPost.setEntity(new UrlEncodedFormEntity(parameters));
 
    HttpClient httpClient = HttpClientBuilder.create().build();
 
    HttpResponse httpResponse = httpClient.execute(httpPost);
 
    BufferedReader in = new BufferedReader(
        new InputStreamReader(httpResponse.getEntity().getContent()));
    String inputLine;
    StringBuffer response = new StringBuffer();
 
    while ((inputLine = in.readLine()) != null) {
      response.append(inputLine);
    }
    in.close();
 
    assertTrue(response.toString().contains("Response for id 5"));
    assertTrue(response.toString().contains("filter for ALL."));
 
  }
 
}
```
</details>
<br>

## JSON

### Use JSON in Virtualized Response

This service is configured to respond to GET requests that are defined using the forGet(String url) method with a message that contains JSON body as defined by the JSON_EXAMPLES_PORTFOLIO variable. The JSON response is converted to a POJO CaPortfolio class.

<br>

**Using JSON**:

```java
private static final String URL = "http://www.ca.com/portfolio";
 
private static final String JSON_EXAMPLES_PORTFOLIO = "{\n"
    + "  \"productNamesList\": [\n"
    + "    \"CA Server Automation\",\n"
    + "    \"CA Service Catalog\",\n"
    + "    \"CA Service Desk Manager\",\n"
    + "    \"CA Service Management\",\n"
    + "    \"CA Service Operations Insight\",\n"
    + "    \"CA Service Virtualization\"\n"
    + "  ]\n"
    + "}";
 
@Rule
public VirtualServerRule vs = new VirtualServerRule();
 
@Test
public void testVirtualizeJsonResponse() throws IOException {
  forGet(URL).doReturn(
      okMessage()
          .withJsonBody(JSON_EXAMPLES_PORTFOLIO)
  );
 
  HttpGet httpGet = new HttpGet(URL);
  HttpClient httpClient = HttpClientBuilder.create().build();
  HttpResponse httpResponse = httpClient.execute(httpGet);
 
  assertEquals(200, httpResponse.getStatusLine().getStatusCode());
 
  BufferedReader in = new BufferedReader(
      new InputStreamReader(httpResponse.getEntity().getContent()));
  String inputLine;
  StringBuffer response = new StringBuffer();
 
  while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
  }
  in.close();
 
  Gson gson = new Gson();
 
  CaPortfolio portfolio = gson.fromJson(response.toString(), CaPortfolio.class);
 
  assertNotNull(portfolio);
  assertNotNull(portfolio.getProductNamesList());
  assertTrue(portfolio.getProductNamesList().size() == 6);
  assertTrue(portfolio.getProductNamesList().contains("CA Service Management"));
 
}
```

### Use JSONPath

This service is configured to response to POST requests that are defined using the forPost(String url) method with a JSON body that matches the defined JSONPaths:

* **JSONPath "$.portfolio.id"**  
    **Note:** This path must exist in the request body.
* **JSONPath** "$.portfolio.year"  
* **Value:** Evaluate to 2017  
* **JSONPath** "$.portfolio.year"  
* **Value:** Evaluate to a string that contains "17"  
* **JSONPath?"$.portfolio.productNamesList"**  
Evaluate to JSONArray
* **Note:** The JSON array must contain "CA Service Management".

As you can see, you can use predefined methods with only string values, or use predefined matchers for more complex matching.

**JsonPath Example:**

```java
private static final String URL = "http://www.ca.com/portfolio";
 
private static final String JSON_EXAMPLES_PORTFOLIO = "{"
    + "\"portfolio\": {\n"
    + "   \"id\": \"1\",\n"
    + "   \"year\": \"2017\",\n"
    + "  \"productNamesList\": [\n"
    + "    \"CA Server Automation\",\n"
    + "    \"CA Service Catalog\",\n"
    + "    \"CA Service Desk Manager\",\n"
    + "    \"CA Service Management\",\n"
    + "    \"CA Service Operations Insight\",\n"
    + "    \"CA Service Virtualization\"\n"
    + "  ]\n"
    + "}}";
 
@Rule
public VirtualServerRule vs = new VirtualServerRule();
 
private static final String RESPONSE = "JSON received!";
 
 
@Test
public void testJsonPath() throws Exception {
  forPost(URL)
      .matchesBodyPayload(matchesJsonPath("$.portfolio.id"))
      .matchesBodyPayload(matchesJsonPath("$.portfolio.year", "2017"))
      .matchesBodyPayload(matchesJsonPath("$.portfolio.year", contains("17")))
     ?.matchesBodyPayload(matchesJsonPath("$.portfolio.productNamesList", hasItem("CA Service Management")))
      .doReturn(
          okMessage().withStringBody(RESPONSE)
      );
 
  HttpClient client = HttpClientBuilder.create().build();
  HttpPost request = new HttpPost(URL);
 
  StringEntity params =new StringEntity(JSON_EXAMPLES_PORTFOLIO);
  request.addHeader("content-type", "application/json");
  request.setEntity(params);
  HttpResponse response;
 
  response = client.execute(request);
 
  BufferedReader rd = new BufferedReader(
      new InputStreamReader(response.getEntity().getContent()));
  StringBuffer result = new StringBuffer();
  String line;
  while ((line = rd.readLine()) != null) {
    result.append(line);
  }
 
  String body = result.toString();
 
  assertEquals(200, response.getStatusLine().getStatusCode());
  assertNotNull(body);
  assertEquals(RESPONSE, body);
}
```

**Complete Source Code for JSON Example**  

<details> 
  <summary> Click here to show the POJO class </summary>

**Example POJO class**

******************************************************************************
 Copyright (c) 2017 CA.  All rights reserved.

 This software and all information contained therein is confidential and
 proprietary and shall not be duplicated, used, disclosed or disseminated
 in any way except as authorized by the applicable license agreement,
 without the express written permission of CA. All authorized reproductions
 must be marked with this language.
 
 EXCEPT AS SET FORTH IN THE APPLICABLE LICENSE AGREEMENT, TO THE EXTENT  
 PERMITTED BY APPLICABLE LAW, CA PROVIDES THIS SOFTWARE WITHOUT  
 WARRANTY OF ANY KIND, INCLUDING WITHOUT LIMITATION, ANY IMPLIED  
 WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE. IN  
 NO EVENT WILL CA BE LIABLE TO THE END USER OR ANY THIRD PARTY FOR ANY  
 LOSS OR DAMAGE, DIRECT OR INDIRECT, FROM THE USE OF THIS SOFTWARE,  
 INCLUDING WITHOUT LIMITATION, LOST PROFITS, BUSINESS INTERRUPTION,  
 GOODWILL, OR LOST DATA, EVEN IF CA IS EXPRESSLY ADVISED OF SUCH LOSS OR  
 DAMAGE.
 
 ******************************************************************************
 ```java
package com.ca.svcode.dist.examples;
 
import java.util.List;
 
/**
 * POJO for JSON parsing in examples.
 *
 * @author lanal04
 */
public class CaPortfolio {
 
  private List productNamesList;
 
  /**
   * Create instance with given product names.
   *
   * @param productNamesList product names
   */
  public CaPortfolio(List productNamesList) {
    this.productNamesList = productNamesList;
  }
 
  public List getProductNamesList() {
    return productNamesList;
  }
 
  public void setProductNamesList(List productNamesList) {
    this.productNamesList = productNamesList;
  }
}
?
```
</details>

<details> 
  <summary> Click here to show the complete JSON example class </summary>

**Complete JSON example class**

******************************************************************************
 Copyright (c) 2017 CA.  All rights reserved.

 This software and all information contained therein is confidential and
 proprietary and shall not be duplicated, used, disclosed or disseminated
 in any way except as authorized by the applicable license agreement,
 without the express written permission of CA. All authorized reproductions
 must be marked with this language.
 
 EXCEPT AS SET FORTH IN THE APPLICABLE LICENSE AGREEMENT, TO THE EXTENT  
 PERMITTED BY APPLICABLE LAW, CA PROVIDES THIS SOFTWARE WITHOUT  
 WARRANTY OF ANY KIND, INCLUDING WITHOUT LIMITATION, ANY IMPLIED  
 WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE. IN  
 NO EVENT WILL CA BE LIABLE TO THE END USER OR ANY THIRD PARTY FOR ANY  
 LOSS OR DAMAGE, DIRECT OR INDIRECT, FROM THE USE OF THIS SOFTWARE,  
 INCLUDING WITHOUT LIMITATION, LOST PROFITS, BUSINESS INTERRUPTION,  
 GOODWILL, OR LOST DATA, EVEN IF CA IS EXPRESSLY ADVISED OF SUCH LOSS OR  
 DAMAGE.
 
 ******************************************************************************

```java

package com.ca.svcode.dist.examples;
 
import static com.ca.svcode.protocols.http.fluent.HttpFluentInterface.forGet;
import static com.ca.svcode.protocols.http.fluent.HttpFluentInterface.okMessage;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertTrue;
 
import com.ca.svcode.engine.junit4.VirtualServerRule;
import com.google.gson.Gson;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import org.apache.http.HttpResponse;
import org.apache.http.client.HttpClient;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.impl.client.HttpClientBuilder;
import org.junit.Rule;
import org.junit.Test;
 
/**
 * Test class with basic example where is defined virtual service with JSON response.
 *
 * @author lanal04
 */
public class HttpJsonExample {
 
  private static final String URL = "http://www.ca.com/portfolio";
 
  private static final String JSON_EXAMPLES_PORTFOLIO = "{\n"
      + "  \"productNamesList\": [\n"
      + "    \"CA Server Automation\",\n"
      + "    \"CA Service Catalog\",\n"
      + "    \"CA Service Desk Manager\",\n"
      + "    \"CA Service Management\",\n"
      + "    \"CA Service Operations Insight\",\n"
      + "    \"CA Service Virtualization\"\n"
      + "  ]\n"
      + "}";
 
  @Rule
  public VirtualServerRule vs = new VirtualServerRule();
 
  @Test
  public void testVirtualizeJsonResponse() throws IOException {
    forGet(URL).doReturn(
        okMessage()
            .withJsonBody(JSON_EXAMPLES_PORTFOLIO)
    );
 
    HttpGet httpGet = new HttpGet(URL);
    HttpClient httpClient = HttpClientBuilder.create().build();
    HttpResponse httpResponse = httpClient.execute(httpGet);
 
    assertEquals(200, httpResponse.getStatusLine().getStatusCode());
 
    BufferedReader in = new BufferedReader(
        new InputStreamReader(httpResponse.getEntity().getContent()));
    String inputLine;
    StringBuffer response = new StringBuffer();
 
    while ((inputLine = in.readLine()) != null) {
      response.append(inputLine);
    }
    in.close();
 
    Gson gson = new Gson();
 
    CaPortfolio portfolio = gson.fromJson(response.toString(), CaPortfolio.class);
 
    assertNotNull(portfolio);
    assertNotNull(portfolio.getProductNamesList());
    assertTrue(portfolio.getProductNamesList().size() == 6);
    assertTrue(portfolio.getProductNamesList().contains("CA Service Management"));
 
  }
 
}
?
```
</details>
<br>

## Matching

### Advanced Matching for Request

This service is configured to respond to GET requests that are defined using the forGet(String url) method) with specific query parameters and headers:

**Headers**
* **Custom-Header**  
  **Values:** CustomValue  
* **Accept-Language**   
  **Values:** Contains the string "us"

**Query Parameters**

* **tokenQuery**
  **Example:** x4sphj15wqe  
  **Note:** Not case sensitive  
* **Year**  
  **Values:** 2016

**Note:** You can also use references for the given query parameter values from the request in the response body.

As shown, you can use predefined methods with only string values, or use predefined matchers for more complex matching.

<br>

**Advanced matching**:

```java

public class AdvancedHttpUsageExample {
 
  private static final String URL = "http://www.ca.com/portfolio?year=2016&tokenQuery=X4sPhj15WQE";
 
  private static final String JSON_EXAMPLES_PORTFOLIO = "{"
      + "\"portfolio\": {\n"
      + "   \"id\": \"1\",\n"
      + "   \"year\": \"{{argument.year}}\",\n"
      + "  \"productNamesList\": [\n"
      + "    \"CA Server Automation\",\n"
      + "    \"CA Service Catalog\",\n"
      + "    \"CA Service Desk Manager\",\n"
      + "    \"CA Service Management\",\n"
      + "    \"CA Service Operations Insight\",\n"
      + "    \"CA Service Virtualization\"\n"
      + "  ]\n"
      + "}}";
 
  @Rule
  public VirtualServerRule vs = new VirtualServerRule();
 
 
  @Test
  public void testAdvancedHttpUsage() throws Exception {
    forGet(URL)
        .matchesHeader("Custom-Header", "CustomValue")
        .matchesHeader("Accept-Language", contains("us"))
        .matchesQuery("tokenQuery", isEqualIgnoringCaseTo("x4sphj15wqe"))
        .matchesQuery("year", "2016")
        .doReturn(
            okMessage()
                .withJsonBody(JSON_EXAMPLES_PORTFOLIO)
        );
 
    HttpClient client = HttpClientBuilder.create().build();
    HttpGet request = new HttpGet(URL);
    request.addHeader("Accept-Language", "en_us");
    request.addHeader("Custom-Header", "CustomValue");
    HttpResponse response;
 
    response = client.execute(request);
    BufferedReader rd = new BufferedReader(
        new InputStreamReader(response.getEntity().getContent()));
    StringBuffer result = new StringBuffer();
    String line;
    while ((line = rd.readLine()) != null) {
      result.append(line);
    }
 
    String body = result.toString();
 
    assertEquals(200, response.getStatusLine().getStatusCode());
    assertNotNull(body);
    assertTrue(body.contains("2016"));
    assertFalse(body.contains("{{argument.year}}"));
  }

```

### URL Parameters

This service is configured to respond to GET requests defined using the forGet(String url) method with a URL that contains a parameter "{year}" that is matched against the real request URL. You can reference this parameter in the response body using the annotation "{{year}}", which is replaced with a real parameter from the request.

**URL parameter matching**

```java

public class AdvancedHttpUsageExample {
 
  private static final String URL = "http://www.ca.com/portfolio/{year}";
 
  private static final String JSON_EXAMPLES_PORTFOLIO = "{"
      + "\"portfolio\": {\n"
      + "   \"id\": \"1\",\n"
      + "   \"year\": \"{{year}}\",\n"
      + "  \"productNamesList\": [\n"
      + "    \"CA Server Automation\",\n"
      + "    \"CA Service Catalog\",\n"
      + "    \"CA Service Desk Manager\",\n"
      + "    \"CA Service Management\",\n"
      + "    \"CA Service Operations Insight\",\n"
      + "    \"CA Service Virtualization\"\n"
      + "  ]\n"
      + "}}";
 
  @Rule
  public VirtualServerRule vs = new VirtualServerRule();
 
 
  @Test
  public void testAdvancedHttpUsage() throws Exception {
    forGet(URL)
        .doReturn(
            okMessage()
                .withJsonBody(JSON_EXAMPLES_PORTFOLIO)
        );
 
    HttpClient client = HttpClientBuilder.create().build();
    HttpGet request = new HttpGet("http://www.ca.com/portfolio/2017");
    HttpResponse response;
 
    response = client.execute(request);
 
    BufferedReader rd = new BufferedReader(
        new InputStreamReader(response.getEntity().getContent()));
    StringBuffer result = new StringBuffer();
    String line;
    while ((line = rd.readLine()) != null) {
      result.append(line);
    }
 
    String body = result.toString();
 
    assertEquals(200, response.getStatusLine().getStatusCode());
    assertNotNull(body);
    assertTrue(body.contains("2017"));
    assertFalse(body.contains("{{year}}"));
  }

```

<br>

## Complex Assertions

### Verification of Invocation Count

This service is configured to respond to GET requests that are defined using the forGet(String url) method, and test check how many times the virtualized service is invoked.

For more complex asserting, you can also use advanced matchers such as the following:

* moreThan()
* moreThanOrEquals
* lessThan
* lessThanOrEquals()

<br>

**Verification of invocation**

```java

public class VerificationExample {
 
  private static final String URL = "http://www.ca.com/portfolio";
 
  private static final String JSON_EXAMPLES_PORTFOLIO = "{"
      + "\"portfolio\": {\n"
      + "   \"id\": \"1\",\n"
      + "   \"year\": \"{{argument.year}}\",\n"
      + "  \"productNamesList\": [\n"
      + "    \"CA Server Automation\",\n"
      + "    \"CA Service Catalog\",\n"
      + "    \"CA Service Desk Manager\",\n"
      + "    \"CA Service Management\",\n"
      + "    \"CA Service Operations Insight\",\n"
      + "    \"CA Service Virtualization\"\n"
      + "  ]\n"
      + "}}";
 
  @Rule
  public VirtualServerRule vs = new VirtualServerRule();
 
 
  @Test
  public void testInvokedCount() throws Exception {
    forGet(URL)
        .matchesHeader("Accept-Language", contains("us"))
        .doReturn(
            okMessage()
                .withJsonBody(JSON_EXAMPLES_PORTFOLIO)
        ).invoked(2);
 
    HttpClient client = HttpClientBuilder.create().build();
    HttpGet request = new HttpGet(URL);
 
    client.execute(request);
    client.execute(request);
  }
}

```














