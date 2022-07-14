### Diagram

![Component API Diagram (2)](https://user-images.githubusercontent.com/49294244/178893721-7a3dced9-40d1-4ff9-9373-c1f686a3d72b.png)

The above diagram gives you a simplistic view of how the project is organized. We will go over each layer with links to code to further your understanding of the project. If something looks wrong, let us know on our [issues](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/issues) tab! We will correct it right way.

### Controllers

Our [controllers](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/tree/main/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/controllers) is what has our endpoints for the application. All our endpoints should have a base path "/components/*" with its URI appended at the end. You will find our full list of endpoints in our [constants file](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/6eb3fd65dd1f7b083c33d4943d1272e0e692cf95/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/utils/APIConstants.java#L8-L27). Each controller has two endpoints: a fetch all and a data search endpoint (for [example](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/6eb3fd65dd1f7b083c33d4943d1272e0e692cf95/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/controllers/LeaderController.java#L27-L38), leaders controller has two endpoints for each scenario). 

The wonderful thing about our data search endpoint is it is onboarded with JPA. This means your requests can be as loose or detailed as you like. For example, when searching for a leader based on our [request object](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/main/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/dao/request/LeaderRequest.java), you may:

* Search only with ID
* Search with ID and name
* Search with only faction
* Search with all request values

This ability to create loose requests without having to provide all details for each attribute is do to JPA specification. Each endpoint that is a POST has this ability, all our GET endpoints are fetch all scenarios. In the case your request is invalid (such as providing a invalid name for a leader), then the response should return a empty array. No custom errors are reported at this time.

If you wish to see a special edge case search value for a given request, let us know in our [git issues](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/issues) or make a [contribution](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/wiki/How-to-Contribute) to our repo!

### Entities

Description

### Specification

Description

### Repository

Description

### Local H2 Database

Description