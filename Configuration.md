#Description
Project has **SystemProperties** Class that stores public static Strings populated via System.getProperty("key", "defaultValue");

Below are the "keys", you can modify the value for them by using ```-D``` parameter when running ```mvn``` command from terminal or configure System variables when running the project from whatever CI tool you use.

- chromedriverBinaryPath ```(optional)```
> default value is ```"src/test/resources/chromedriver.exe"```

- **jiraRootURL**
> default value is ```"https://jira.atlassian.com"```
> required for curl command to know what address you are hitting with GET and POST requests

- **jiraUsername**
> required for curl command to auth to JIRA (together with password it is Base64 encoded)

- **jiraPassword**
> required for curl command to auth to JIRA (together with username it is Base64 encoded)

- **jiraIssueKeys**
> required for curl command to know which Xray issueKeys you want to import, test, and report back on (read about Xray REST api for info: http://confluence.xpand-addons.com/display/XRAY/Exporting+Cucumber+Tests+-+REST)

- importedScenarioDirectory ```(optional)```
> By default path: ```target/TestsImportedFromJira``` will be used. This directory will be created before tests start, it is where ```curl``` command will output imported test data in a ```"/tests_imported_from_jira.feature"``` file. If you want to change this be careful and not commit unrelated files to your repo by mistake.

- cucumberJsonReportFilepath ```(optional)```
> default value is ```"target/cucumber.json"```
> this .json file is used when posting test results back to JIRA Xray

#Example
- bare minimum example:

```mvn clean verify -DjiraRootURL=https://jira.johndoeinc.com -DjiraUsername=johndoe -DjiraPassword=ilovejanedoe -DjiraIssueKeys=ABC-123;ABC-456```

- exhaustive example:

```mvn clean verify -DchromedriverBinaryPath=C:\user\chromedriver.exe -DjiraRootURL=https://jira.johndoeinc.com -DjiraUsername=johndoe -DjiraPassword=ilovejanedoe -DjiraIssueKeys=ABC-123;ABC-456 -DimportedScenarioDirectory=C:\user\importedTestData -DcucumberJsonReportFilepath=target/mydirectory/myCukesReport.json```

In exhaustive example the user decided that he does not want to use the default properties and overwrote them.