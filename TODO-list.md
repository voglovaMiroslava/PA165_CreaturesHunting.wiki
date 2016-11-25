## Second milestone:
* [x]  Implement Facade layer interfaces and implementations.
* [x]  Everything that should happen in the system must be available through Facade layer interfaces (create entities, deleting them etc);
* [x]  You must have at least 2 non-trivial business functions on Service Layer (the example project contains several of them). Service layer is not always just a place to delegate to DAO.   
Business logika by melo byt neco sloziteho k vypocitani/provedeni nic co by mohlo jit udelat jednoduchym sql dotazem. Nejak by se mohla vazat i s pravidly, co bychom si pro svoji aplikaci vymysleli. Jako priklad: vypsat zbrane ktere by v lokaci mohli byt nejvice potreba a k nim jak moc budou potreba, podle toho vuci jakym monstrum jsou efektivni a jaka monstra se v lokaci nachazi. 
* [x]  All the classes must be wired via dependency injection. Your service objects should obtain an instance of the EntityManager that way;
* [x]  All the facade interfaces must not reference entities, but Transfer Objects only;
* [x]  All service interfaces must reference only entities, not Data Transfer Objects;
* [x]  You can use Dozer framework to map entity instances to transfer objects. The mapping may be done on Facade Layer;
* [x]  Facade layer is used to drive transactions;
* [x]  Change layout of your project to Multimodule Maven project (tutorial here http://maven.apache.org/guides/getting-started/index.html) Your project should have 3 separate modules:
        DAO layer
        Service Layer and Facade Layer implementation
        API layer - just DTOs and facade interfaces!
* [x]  Facade layer will use Service layer and Service layer will use DAO layer;
* [x]  Make sure that DataAccessException or its subclass is thrown in case of any exception on a the DAO layer;
* [x]  Implement simple unit tests for facade layer. Just one simple test per method is enough. This is mainly so that it’s easy to verify the Facade layer works;
* [x]  There must be extensive unit tests for the service layer (particularly for your 2 business functions) and all the tests of service layer must use Mock DAO objects;

## What could be change (from review notes)
* [ ]  nenechavat zakomentovane kody
* [ ]  sjednotit coding style pro sql dotazy, sjednotit psani zavorek u podminek 
* [ ]  ve vsech tridach testovat stejne na null
* [ ]  nepsat u interface public
* [ ]  nemuseli bychom mychat uuid + generated Long
* [ ]  odstranit nedosazitelne casti codu (assert v LocationDaoImpl shouldFindByNullId test )
* [ ]  nepouzivat setId()
* [ ]  nemichat public a private autowired zavislosti


## First milestone:
* [x]  create a project in a Github repository that is publicly accessible (for read) choose a short and descriptive name
* [x]  create some project wiki to publish other information for your project
* [x]  on the project wiki there will be a project description, a use case diagram and a class diagram for entity classes
* [x]  there will be at least two user roles in the use case diagram
* [x]  associations between entities will be present in the class diagram
* [x]  create 4 entity classes for your project
* [x]  create a DAO layer interface (with proper javadoc)
* [x]  create the JPA implementation of the DAO classes (CRUD operations are enough for the first checkpoint
* [x]  create unit tests for DAO classes (use in-memory database)
* [x]  every team member should work with different entities on different parts of the project (e.g. member 1 will create implementation of DAO for entity A, but member 2 will create unit test for entity A)
* [x]  In every class there will  be javadoc @author with the name of the class author. Also you must commit into Git only the changes that you made yourself
* [x]  the project will be built using maven, and make sure you have all dependencies correctly configured, so it is possible to build it using just the command line