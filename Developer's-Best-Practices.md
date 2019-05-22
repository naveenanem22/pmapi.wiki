**1. Timezone best practices:**
In any webapplication, the timestamps and zones play an important role. Any discrepancies to fetch and save time details normally occur in terms of zones result in deep confusion to the user. This requires us to strategise the way we handle this sort of information. 

It is a good practice to maintain the single timezone at application level to avoid any such issues.

How to configure Uniform Timezone:
There are 3 stages Timezone information might change - Middleware, Frontend and Database. As long as it is controlled at middleware layer, the frontend is free to convert and render the data according to user's locale. Since the database server has its own timezone configuration, we have to force it to ignore those details and save what the middleware sends.

Config at middleware: 
1. Since any java based application or web servers work as per JVM's timezone. Pass timezone information as the jvm arguments or tomcat's jvm arguments : `-Duser.timezone = UTC`
2. If using Hibernate 5.3 or higher with Spring, following parameter need to be updated in spring-bean configuration file
`<prop key="hibernate.jdbc.time_zone">UTC</prop>`
3. Forcing database to ignore its own configuration:
Eg: MySQL: Put the following parameters in the connection string
`<property name="url" value="jdbc:mysql://localhost:3306/<databasename>?useLegacyDatetimeCode=false&amp;useTimezone=true&amp;serverTimezone=UTC"></property>`

**2. Constants**
Use property files to configure application constant data such as - error codes, error messages, user messages and validations
Use properties files also for configuring environment data

**3. Validations**
* _Server Side:_ These validations are mainly to protect against attacks. For example, we can display a field(First Name) as mandatory in the form and restrict users not to submit until that is supplied with the help of javascript. But hackers may work around it and send malicious data. Server side validations defend these kind of attacks. Normally the rule is to never trust user data. This means that some of the validations are redundant since we may do the same validations at front-end too.
* _Client Side:_ User experience. All the validations done at front-end to enhance user experience. These include some of the validations performed at server-side as well. This is redundant but has to provide a better and faster experience. Since if there is an issue the javascript itself will block and show the error message rather than browser waiting to see the exception.
* _Database level:_: These are not really the validations but to employ constraints - Foreign Key and Primary Key etc - to ensure some of the basic business rule are met.

**_Business rules:_** These are a type of validations normally scattered across Frontend, Serverside and Database level.
1. Database: Foreign Key constraints, Unique and NotNull etc.
2. Front end: Data format, Mandatory fields etc
3. Server side: Data format, Mandatory fields validations at Controller, Business Rule validations at Service layer.

**4. Exception Handling at various levels**
As a normal practice, all the checked exceptions should be caught and handled to throw customized error messages to user with the help of exception mappers.
Note 1: We should never catch Hibernate or Spring related unchecked exceptions as they involve rollback flow and better let it managed by respective frameworks. But we can map them to custom Exception Mapper to provide meaningful error messages to the user. 
Note 2: Here, handling-checked exceptions  is to catch in try-catch block whereas mapping is to check if the respective exception occurred and try to provide error messages to user.

**5. Need to update primary key**
When there is a need to update primary key column of a row in a table,
1. Do not permit if that is the only pk column for the table. Try to avoid this as much as possible. But can be considered upon business usecase.
2. Permit if there are additional primary key columns for the table. This can be handled by receiving old and new values for the column in the model object.

**6. Coding guidelines**
1. Database: all small and separations with underscore(_).
2. Middleware: camelCase
3. Java Package naming: Use the plural for packages with homogeneous contents and the singular for packages with heterogeneous contents.
Eg: A package named com.myproject.task does not mean that each contained class is an instance of a task. There might be a TaskHandler, a TaskFactory, etc. A package named com.myproject.tasks, however, would contain different types that are all tasks: TakeOutGarbageTask, DoTheDishesTask, etc.

**7. Configuration data**
There will be predominantly 2 places where the application's configuration data must be maintained - Database lookup table, Property files. Following is the list of various types of configuration data and the designated storage space.
1. Property/Field validation constants(score type, gender etc): These belong to of type -Never changing. Hence can be saved in Middleware code or Property files.
2. Status codes(Timesheet approval status, Project status etc): This data along with other such data which normally change based on functionality should go to Database.
REFERENCE: https://weblogs.sqlteam.com/jeffs/2006/02/10/9002/

**8. File Uploads**
There are two ways to do handle file-uploads to the system
1. File-System on the Server: This less secure, ACID-lack solution and faster and efficient solution. 
2. Database:This is ACIDic, secure and little slow-performance option.
REFERENCE: https://dzone.com/articles/which-is-better-saving-files-in-database-or-in-fil

**9. Coding Guidelines**
Return Positive and Throw Negative: There are normally two outcome of a method execution - Positive and Negative.
Positive means that the method executed in the expected manner without any side effects. Whereas Negative indicates there is something unwanted. Convention is to return any positive outcome such as - list of records, boolean-true or String etc - which can be used in the calling function. When the method execution fails, throw an exception(runtime) instead of returning false hence the exception gets caught in the exception mappers and corresponding response will be returned to the API consumer with relevant error-code.
The exception can be thrown not just for unexpected system failure but also scenarios like - No records found, Record cannot be updated etc.

**10. Database - id column for each Table**
The process of table design mandates to have id column for each table and it will be referred to access a record as that will be the primary key.
Note: The catch sometimes is that developers may get confused with the tables such as 'employee' and 'user' etc where 'id' does not mean EmployeeID.
* The 'id' column in the 'employee' table is id of the table but does not carry any functional/business significance as in EmployeeID given to Employee by the Organization.
* Same is the case where 'id' column of the 'user' table is the id of the table and should not get confused with UserID that we used to authenticate

**11. Practices for DAO/Controller/Service:**
* Services: Write the business logic. Process the data from Controller and pass it to DAO. Process data from DAO and pass it to Controller.
* DAO: The whole SQL code to persist and fetch data.
* Controller: Route request to appropriate Service method.

**Practices for Configuration data:**
* What configuration-data for which client need to send - Ids than the names?
_Status codes_: Usecase is to close a ticket. For that, Client need to send the TicketId and Status. As Status Codes are normally kind of configuration data and client have them in the form of MasterData. Hence, sending code rather than name is appropirate. Rest of the cases, we need to send the name where the master-data is not maintained at Client or Middleware.
_Role codes_
* What configuration-data for which client need to send - names not Ids?
_Department list_: 
_Locations_



