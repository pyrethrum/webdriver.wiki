## webdriver-precore

Releases are somewhat manual at this stage. 

1. [ ] check the latest version of [webdriver](https://www.w3.org/standards/history/webdriver2/) is covered
   - [ ] update all links in documentation and source by doing a global replace for the date portion of the url
   - [ ] diff the spec from the last version and ensure any api changes are accounted for
   - [ ] manually copy the latest endpoints to `endPointsCopiedFromSpc` and errors to `errorsFromSpec`
   - [ ] make sure any new endpoints are hit in the `WebDriverE2EDemoTest`
2. [ ] run all unit tests in `webdriver-precore`
3. [ ] run all unit tests in `webdriver-examples` - note these may be a bit flaky depending on how "the internet" is running. Failures in these demo tests don't necessarily mean the precore API is failing, as long as the integration between the driver and the API is OK we should be good to go.
4. [ ] check the 