You can define a sorting method for the test results within the [configuration](/Hargne/jest-html-reporter/wiki/configuration) with the option named `"sort"`.

## Available Methods
`"default"`

*Default setting.*
Returns the test results in the same order as they were provided from Jest.

`"status"`

Sorts test cases according to their status in the following order:

**Pending > Failed > Passed**

Please note that this will split test suites that have test cases with different statuses