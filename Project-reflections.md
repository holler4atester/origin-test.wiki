# Areas for improvement

## Locator strategy

### Energy Plan selector

The quick demo drives an e2e test by selecting the 1st plan in the list matching to name like 'Origin Basic'
- subject to matching to the wrong plan

**Improvement:** extract unique element from the link like `[href$="${planId}.pdf"]` to determine what to click on

### Address Search
Consider verifying the address code is correct for the search results 

### PDF parsing and improved pdf verification

Given the pricing PDF is the most important output of the pricing workflow, more focus should be put on verifying the pdf content (& layout) 
- 'pdf-parse' library offers capability to 'get table', 'get screenshot' which could be used for more robust checks 
- consider dependencies on external packages, and consider alternative to parse, and verify the PDF by own code

### Synchronisation 
If flakiness develops around waiting for pricing results to render, or pdf tab to load.. 
Consider intercepting the underlying network call and waiting for it to return a 200 before proceeding to next test steps


## Data driven tests according to overall test strategy 
The tests would be better driven by data (address inputs, address IDs, energy plans, plan IDs etc)

Depending on the focus of the test, one of these options (or variant of) might be suitable: 

1. Component tests for UI - mock web service response 

Webservice response for end point: `/energyDocs/address/<addressId>?customerType=<type>`
- returns the list of plan IDs, plan names, bpiUrls that render on the UI 

Consider using playwright's `await page.route` to intercept the request to the back end service, and mock the response so that the tests can be driven from known, stable data

Example

```
await page.route('**/energyDocs/address/**', async (route) => { await route.fulfill({ status: 200, contentType:'application/json', body: JSON.stringify({ fuelEligibility: { electricity: "01", gas: "01" }, energyDocuments: [ mocked data response  ] }) }); });
```

2. Integration tests

Drive test inputs from data fixture in test framework, and verify the web service and UI response is correct for those inputs

Use json to represent search inputs and expected address IDs, 
and plan IDs, with expected mapping to plan name, bpiUrl etc

Iterate tests against this data to cover each ID and make sure that the website displays the correct plan name, directs to correct URL for plan ID, and contains the plan ID within the text of the PDF 

3. E2E tests

Using given addresses and energy plans, drive the tests across the key user journeys to verify the E2E workflow and key outputs







