#Description
Project has **SystemProperties** Class that stores public static Strings populated via System.getProperty("key", "defaultValue");

Below are the "keys", you can modify the value for them by using ```-D``` parameter when running ```mvn``` command from terminal or configure System variables when running the project from whatever CI tool you use.

- chromedriverBinaryPath
> test
- jiraRootURL
- jiraUsername
- jiraPassword
- jiraIssueKeys
- importedScenarioFilepath

#Example
```mvn clean verify ....TODO```