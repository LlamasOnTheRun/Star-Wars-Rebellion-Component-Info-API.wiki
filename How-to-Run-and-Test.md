The API will need a few tools to be downloaded in order to run

* JDK 16
* Gradle v7.1.1

Be sure to set up the project with the root directory being "Component-Info-API", as the gradle build dependencies are located here

We currently use InteliJ IDE to run and test our projects locally. It is recommended to use this IDE when working with this project so we can help troubleshot issues we commonly see

If everything is downloaded correctly, run `./gradlew clean build` and a message of `BUILD SUCCESSFUL` should appear. This command will remove any build folders previously generated and run our unit test cases.