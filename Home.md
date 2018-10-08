# Screening Admin Service:

The screening admin service provides administrators control over questions asked during candidate screenings. The functionality that this application affords administrators with is the ability to modify questions and their respective organizational hierarchies. The service provides CRUD functionality to the following Caliber entities: question, bucket, skill-type, and weight.

The project was created with the intent of combining several related Gambit services into a single entity. Projects that were packaged together include: question-service, question-bucket-service, and skills-service. The intent of combining these services is to provide a more manageable micro-service architecture. 

# Configuration
See README!

Testing was done with an in-memory H2 database. Necessary data to create & populate this database lives in the following files (in src/main/resources): application.yml, data.sql, and schema.sql.

From the [spring documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/howto-database-initialization.html): “Be careful when switching from in-memory to a ‘real’ database that you do not make assumptions about the existence of the tables and data in the new platform. . . In a JPA-based app, you can choose to let Hibernate create the schema or use schema.sql, but you cannot do both. Make sure to disable spring.jpa.hibernate.ddl-auto if you use schema.sql.”

# Entity Relational Diagram
![Admin Service ERD](https://www.lucidchart.com/publicSegments/view/2c4903a5-18d9-44d6-95e5-b6785974d0e7/image.jpeg)

# Documentation
Documentation is provided with Javadocs. Javadocs are HTML pages that are easy to navigate and read. The javadocs program is part of the JDK, so no additional software needs to be downloaded. To generate your own javadocs: 
* Get a list of all the java files in your project separated by spaces (including pathnames)
  * NOTE: Unfortunately javadoc does not read input from stdin, and using a method like `find -name *.java -exec javadoc {} \;` will overwrite output files for each call
  * Can easily generate a list by running the following command (in Bash):
    * `find -name *.java | awk 'BEGIN{ORS=" "}{print}'`
* Run `javadoc <paste output of awk command here>` 
  * Some useful options here will be:
    * `-private` - show all public/protected/default/private data members and methods of a class
    * `-d` - specifies the directory to place output files
    * `-author` - uses the @author annotation in each class
* Tada!

Most likely, running the javadoc tool will generate a lot of errors / warnings, but these can be ignored as they are not fatal in generating the HTML documents. These could probably cleared up with some additional configuration, in the future. To view our javadocs, go to
[Javadocs](https://htmlpreview.github.io/?https://github.com/revaturelabs/screening-admin-service/blob/1805-Showcase/docs/index.html)

Swagger annotations have also been added to provide a model of the API.
To view Swagger documentation, start the screening-admin-service and navigate to:\<hostName:portNumber>/screening-admin/users/documentation/v2/api-docs

# Testing

JUnit tests were written to test each entity's service implementations. Due to refactoring of the Caliber entities, we needed a way to know whether our refactors were functioning properly and the behavior of the entities was anticipated (proper insertions, deletions, updates, etc. within the database). These tests are available in the /src/test/java/com/revature/caliber/services directory.

RestAssured tests were written to test the functionality of our controller endpoints. The tests are available in the following directory: /src/test/java/com/revature/caliber/controllers.

Tests were written with Postman to test functionality of endpoints for the the RESTful service. These postman tests are available in the /test/ directory. A Postman test is expected to be written for each ApiResponse that the controller returns. 

## Release Notes
The screening admin service allows caliber to access and persist data from the UI. It can retrieve, create, update, and retrieve objects (Weight, SkillType, Category, Bucket, Question). 
