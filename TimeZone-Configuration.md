## Configuration:
### Application Configuration:
Specify the following datasource configuration under spring's config file:
`<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource"> 	`
        `<property name="driverClassName"  value="com.mysql.jdbc.Driver"></property>  `
        `<property name="url" value="jdbc:mysql://localhost:3306/pmapinew?useLegacyDatetimeCode=false&amp;useTimezone=true&amp;serverTimezone=UTC"></property>  `
        `<property name="username" value="root"></property>  `
        `<property name="password" value="root"></property>  `
    `</bean>  `

### At Tomcat Server or JVM: UTC is to be setup by default as VM Arguments
`-Duser.timezone="UTC"`