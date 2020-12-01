Welcome to the KarateTestAutomationSetup wiki!

1. Download maven from below link and unzip any directory.

[Download maven](https://maven.apache.org/download.cgi)

![downloadMaven](https://github.com/mustafaerbay/KarateTestAutomationSetup/blob/main/downloadMaven.PNG)

2. Add Maven path to the environment variables

![environmentVariables](https://github.com/mustafaerbay/KarateTestAutomationSetup/blob/main/environmentVariables.PNG)

3. Check java version
`java -version`

![javaVersion](https://github.com/mustafaerbay/KarateTestAutomationSetup/blob/main/javaVersion.PNG)


4. Run below script to generate folder structure by maven

`mvn archetype:generate "-DarchetypeGroupId=com.intuit.karate" "-DarchetypeArtifactId=karate-archetype" "-DarchetypeVersion=0.9.6" "-DgroupId=com.mycompany" "-DartifactId=myproject" "-Dversion=0.1"
`

![folderStructure](https://github.com/mustafaerbay/KarateTestAutomationSetup/blob/main/folderStructure.PNG)

5. After that go to myproject directory and run test.

`mvn test`

![mvnTest](https://github.com/mustafaerbay/KarateTestAutomationSetup/blob/main/mvnTest.PNG)


6. Summary Test results
![karate-summary](https://github.com/mustafaerbay/KarateTestAutomationSetup/blob/main/karate-summary.PNG)

7. users Feature test result
![usersFeature](https://github.com/mustafaerbay/KarateTestAutomationSetup/blob/main/usersFeature.PNG)