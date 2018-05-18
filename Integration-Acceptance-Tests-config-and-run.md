These tests are run through the use of **Selenium**.

The following is required to run integration tests in ```acceptanceTests.py```:

### Running test file:
```
python acceptanceTests.py
```
### Local Config:
Ensure server is running for the following address to be reached
```
self.browser.get("http://127.0.0.1:3000")
```

### Azure Config:
```
self.browser.get("http://sharemyshopping.azurewebsites.net")
```
### When creating a new test:
Ensure test function begins with ```test_``` followed by the name of the test
```
def test_testName(self):
```