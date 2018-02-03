# Installation
```shell
npm install jest-html-reporter --save-dev
```

# Usage
Configure Jest to process the test results by adding the following entry to the Jest config (jest.config.js):
```JSON
{
	"testResultsProcessor": "./node_modules/jest-html-reporter"
}
```
Then when you run Jest from within the terminal, a file called *test-report.html* will be created within your root folder containing information about your tests.

### Alternative usage with package.json
Although jest.config.js is specifically created for configuring Jest (and not this plugin), it is possible to configure Jest from within package.json by adding the following as a new line:
```JSON
"jest": { "testResultsProcessor": "./node_modules/jest-html-reporter" }
```

# Node Compatibility
This plugin is compatible with Node version `^4.8.3`