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
* _Server Side:_ These validations are mainly to protect against attacks. For example, we can display a field(First Name) as mandatory in the form and restrict users not to submit until that is supplied with the help of javascript. But hackers may work around it and send malicious data. Server side validations defend these kind of attacks. Normally the rule is to never trust user data.
* _Client Side:_ User experience. All the validations done at frontend to enhance user experience. 
* _Business rules:_ These are a type of validations normally scattered across Frontend, Serverside and Database level.
Eg: Foreign Key constraints

**4. Exception Handling at various levels**
DAO Layer exceptions: Violations related to foreign key or primary key failures are called Persistence related exceptions. These should not be handled directly at DAO layer. A new persistence exception can be thrown to service layer to be handled. The service layer then propagates the same back to Controller where it gets handled accordingly.
User validated exceptions: All constraint validations are caught and mapped to respective error codes according to the Constraint type. These need not be explicitly caught as they are being handled by Hibernate validators framework.

