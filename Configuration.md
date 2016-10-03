#Description
Project has **SystemProperties** Class that stores public static Strings populated via System.getProperty("key", "defaultValue");

Below are the "keys", you can modify the value for them by using ```-D``` parameter when running ```mvn``` command from terminal or configure System variables when running the project from whatever CI tool you use.

1 chromedriverBinaryPath -- test
2 jiraRootURL
3 jiraUsername
4 jiraPassword
5 jiraIssueKeys
6 importedScenarioFilepath

#Example
```mvn clean verify ....TODO```