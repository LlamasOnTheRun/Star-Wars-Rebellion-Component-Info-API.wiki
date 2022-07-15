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

The [entities](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/tree/main/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/dao/entities) for our application define how our tables are organized in our H2 and how relationships are formed between other entities. Let's take the [System entity](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/main/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/dao/entities/System.java) as a example. All our entities have an [id](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/6eb3fd65dd1f7b083c33d4943d1272e0e692cf95/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/dao/entities/System.java#L19) associated with it based on when it was created in our H2DataLoader. We also can define how various entities relate to one another. In our example, each System has a neighboring System and belongs to a certain Region. We define this with JPA annotations like [@ManyToOne](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/main/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/dao/entities/System.java#L21) due to many System's belonging to one Region and [@OneToOne](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/6eb3fd65dd1f7b083c33d4943d1272e0e692cf95/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/dao/entities/embeddables/SystemMapping.java#L14) given that a System have another System for each direction.

These types of relationships can be found for many other entities, which often creates complex JSON responses that become data rich enough to solve many use cases. We are certain that these relationships will grow in number over time (For example, a case could be made to provide Units produced or mentioned in Action Cards or Mission Cards).

Note, Java objects that are used to group values for a given entity are found [here](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/tree/main/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/dao/entities/embeddables). We felt it was wise to separate these types of objects to another folder to give further clarity on how our dao's (Data Access Objects) are used. 

### Specification

Our [specification classes](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/tree/main/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/specification) is what allows us to define the search criteria (Using Criteria API under the hood) for a given DB query. This is regulated based on the request object for a given endpoint. We felt a request object was better suited for specification versus the entity itself so we can make more complex search requests in future. 

Each request value is checked for a [null, blank, or > zero scenario](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/6eb3fd65dd1f7b083c33d4943d1272e0e692cf95/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/specification/UnitSpecification.java#L25) if applicable. If a request value is found  properly populated, it will be added to the search through [predicate and criteria builder](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/6eb3fd65dd1f7b083c33d4943d1272e0e692cf95/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/specification/UnitSpecification.java#L56). Most of these additions are "equals to" cases, however, updates can be made for more advanced queries. 

Admittedly, this design for specification was borrowed from [Iram Butt's](https://www.appsdeveloperblog.com/author/irambutt/) article [Specification & Predicate: Advance Search and Filtering in JPA](https://www.appsdeveloperblog.com/specification-predicate-advance-search-and-filtering-in-jpa/) and provided us great guidance when implementing specification. I encourage you to give it a read to learn more about this design pattern. 

### Repository

Our [repositories](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/tree/main/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/repositories) is what creates our table in H2 DB and enables JPA features. There is little variety in these interfaces as a ["findAll(Specification<Entity>)"](https://github.com/LlamasOnTheRun/Star-Wars-Rebellion-Component-Info-API/blob/6eb3fd65dd1f7b083c33d4943d1272e0e692cf95/Component-Info-API/src/main/java/com/starwars/rebellion/ComponentInfoAPI/repositories/MissionCardRepository.java#L12) should only be available.

### Local H2 Database

Description