# Middleware:
* Java 8
* Spring 4.2.1
* Hibernate 5.3.1 : Slowly will stop using Hibernate and completely use Jackson instead.
* mysql-jdbc-connector 5.1.6
* Jersey 2.27 + Jackson 2.27
* Jersey-Spring4 2.27
* Tomcat 8.0.23
* Spring JDCBTemplate

Note: Please refer to pom.xml file for detailed configuration.

# Database server: 
* MySQL 5.6

Configuration:
Application Configuration:
Specify the following datasource configuration under spring's config file:
`<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource"> 	`
        `<property name="driverClassName"  value="com.mysql.jdbc.Driver"></property>  `
        `<property name="url" value="jdbc:mysql://localhost:3306/pmapinew?useLegacyDatetimeCode=false&amp;useTimezone=true&amp;serverTimezone=UTC"></property>  `
        `<property name="username" value="root"></property>  `
        `<property name="password" value="root"></property>  `
    `</bean>  `

At Tomcat Server or JVM: UTC is to be setup by default as VM Arguments
`-Duser.timezone="UTC"`