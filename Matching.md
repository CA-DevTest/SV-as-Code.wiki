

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
