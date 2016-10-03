#Description
Project has **SystemProperties** Class that stores public static Strings populated via System.getProperty("key", "defaultValue");

Below are the "keys", you can modify the value for them by using ```-D``` parameter when running ```mvn``` command from terminal or configure System variables when running the project from whatever CI tool you use.

- chromedriverBinaryPath
> With this key you can overwrite the default path location of chromedriver.exe (this binary is present in the project, I doubt you will need to overwrite it);

- jiraRootURL
> required for curl command to know what address you are hitting (default is: https://jira.atlassian.com)

- jiraUsername
- jiraPassword
- jiraIssueKeys
- importedScenarioFilepath

#Example
```mvn clean verify ....TODO```