#Description
Project has **SystemProperties** Class that stores public static Strings populated via System.getProperty("key", "defaultValue");

Below are the "keys", you can modify the value for them by using ```-D``` parameter when running ```mvn``` command from terminal or configure System variables when running the project from whatever CI tool you use.

- chromedriverBinaryPath
> With this key you can overwrite the default path location of chromedriver.exe (this binary is present in the project, I doubt you will need to overwrite it);

- jiraRootURL
> required for curl command to know what address you are hitting (default is: https://jira.atlassian.com)

- jiraUsername
> required for curl command to auth to JIRA (together with password it is Base64 encoded)

- jiraPassword
> required for curl command to auth to JIRA (together with username it is Base64 encoded)

- jiraIssueKeys
> required for curl command to know which Xray issueKeys you want to import (read about Xray REST api for info: http://confluence.xpand-addons.com/display/XRAY/Exporting+Cucumber+Tests+-+REST)

- importedScenarioFilepath
> By default path: ```src/test/resources/TestsImportedFromJira``` will be used. If you want to change this be sure to be careful with ```.gitignore``` file and not commit unrelated files to your repo by mistake.

#Example
```mvn clean verify ....TODO```