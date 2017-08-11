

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
