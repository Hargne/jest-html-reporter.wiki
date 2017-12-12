### pageTitle (string)
*[Default: "Test Suite"]*

The title of the document. This string will also be outputted on the top of the page.

### outputPath (string)
*[Default: "./test-report.html"]*

The path to where the plugin will output the HTML report. The path must include the filename and end with .html

### includeFailureMsg (boolean)
*[Default: false]*

If this setting is set to true, this will output the detailed failure message for each failed test.

### styleOverridePath (string)
*[Default: null]*

The path to a file containing CSS styles that will override the default styling of the report. The plugin will search for the file from the root directory, therefore there is no need to prepend the string with ./ or ../

Have a look at [./src/style.js](https://github.com/Hargne/jest-html-reporter/blob/master/src/style.js) for a reference to the IDs and classes available for styling.

### Example configuration (package.json)
```JSON
{
	...
	"jest-html-reporter": {
		"pageTitle": "Your test suite",
		"outputPath": "test-report/index.html",
		"includeFailureMsg": false,
		"styleOverridePath": "src/teststyle.css"
	}
}
```