The API will need a few tools to be downloaded in order to run:

* JDK 16
* Gradle v7.1.1

Be sure to set up the project with the root directory being "Component-Info-API", as the gradle build dependencies are located here

We currently use Intellij IDE to run and test our projects locally. It is recommended to use this IDE when working with this project so we can help troubleshot issues we commonly see

If everything is downloaded correctly, run `./gradlew clean build` and a message of `BUILD SUCCESSFUL` should appear. This command will remove any build folders previously generated, download dependencies we use in our project, and run our unit test cases.

If you wish to see all unit test cases being executed only, you can run `./gradlew test`. There are +300 test cases available to see. Below is a example of command in Intellij:

![image](https://user-images.githubusercontent.com/49294244/180123805-02d66fa5-7d5f-4b1b-a655-36c5dd6c3385.png)


At this point, we can now run our application in local. We use Intellij Application configuration to run our project. The config should look like the below:

![image](https://user-images.githubusercontent.com/49294244/180119179-6e5a6a1c-ddf9-43af-8aa5-0a07c679e361.png)

If you config is set up properly, you should be able to see logs appear with message `Started ComponentInfoApiApplication in X.X seconds`. Below is a visual example:

![image](https://user-images.githubusercontent.com/49294244/180119746-f5c1b0c0-b102-4a65-8199-1e969716ede1.png)

From here, you should be able to invoke HTTP requests to the localhost instance on port 8080. The URL domain would be `localhost:8080` in this case. We personally use the tool Postman to make these requests. To see what endpoints are available, see our [Endpoints](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/wiki/Endpoints) wiki page and explore! Below is a visual example of a few HTTP calls:

![image](https://user-images.githubusercontent.com/49294244/180121462-f14c6036-7f0f-4b5b-9b34-e0cf2a4a2ca6.png)
![image](https://user-images.githubusercontent.com/49294244/180122211-62cebf9c-c839-4ca6-aec1-cdce7d295c16.png)
![image](https://user-images.githubusercontent.com/49294244/180122491-15c074e4-117e-4f95-8baa-3557c89b7a5b.png)

Below is a text representation of the above request:

```
POST /components/leaders HTTP/1.1
Content-Type: application/json
User-Agent: PostmanRuntime/7.29.0
Accept: */*
Postman-Token: 341186e6-df6f-49b4-a739-1690c0803a91
Host: localhost:8080
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Content-Length: 60
 
{
"faction": "IMPERIAL",
"startingLeader": true
}
 
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Type: application/json
Transfer-Encoding: chunked
Date: Thu, 21 Jul 2022 03:16:13 GMT
Keep-Alive: timeout=60
Connection: keep-alive
 
[{"id":16,"name":"General Tagge","rank":"GENERAL","groundTacticDraw":2,...
```