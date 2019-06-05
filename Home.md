Welcome to the pmapi wiki!

The PMAPI is part of a continuous APIs development

**Motto**: Now a days, the information exchange across various corporations/institutions/organizations involves lot of manual intervention which is associated with delay and costs. The aim is to convert the existing systems into Web apis and develop new systems with in built api exposing capabilities so that the systems can exchange the data and eventually reduce the manual effort.

**Introduction**: PMAPI is an API based HRMS solution built with open source technologies. Various modules -Payroll, Employee information, Talent engagement, Time sheets and Recruitment & On-boarding - in the system are exposed as light-weight Restful webservices to be consumed by desktop/mobile applications.

The application developers have the flexibility to choose any combination of modules(Payroll+Employee Info or Talent Engagement+TimeSheets etc) to integrate so that they can offer solutions to their customers. Since each module is kind of completely independent and all the APIs belonging to it are related and come under single business scope.

**Phase-wise architecture targets**:

**Phase 1:** RESTApis without Microservices

Create each Project as Individual Software which is supposed to be deployed as a single independent service.
Target is to sell/market the applications as standalone though the idea is to have a single database for all the applications. The idea of shared database for all these projects is to be flexible enough in querying data directly on its own rather than depending on other project's APIs. 
* ItsHelpdesk
* PMAPI
* Recruitment and OnBoarding
* Timesheets
* Payroll

**Phase 2:** RESTApis with Microservices architecture

Re-architect the whole application into services.
* Step 1: Decompose each application(ItsHelpdesk, ROBApi, Timesheets, Payroll etc) into multiple smaller services.
Eg: 
1. ItsHelpdesk: User Service,AuthService, Ticket Service, Dashboard service, Ticket Messages.
Each service will have its own database.

1. ROBApi: User Service, AuthService, Candidate Service, Job Service etc(The decomposition is for the sake of idea but not final)

From the above decomposition, we can re-use User Service/ AuthService for all the other micro-services.

* Step 2: Establish the communication among services using Eureka(Netflix directory discovery server) etc

**Phase 3:** Soon...
