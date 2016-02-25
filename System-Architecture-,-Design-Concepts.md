### Modules / Subsystems, Functionality, Decomposition, General Structure

Web application “Social Community” have modul architecture. Each module is separete part of project. This architecture give for simplifies development and support web application. Also application have mvc architecture(Model-View-Controller). MVC pattern need for simple modification and extension application every component without essential changes in the others. Application may divided into next layers and parts:

Model (Domain). The model provides knowledge: data and methods of work with these data, responding to requests by changing its state. A domain model implemented as an object model within a layer that uses a lower-level layer for persistence and "publishes" an API to a higher-level layer to gain access to the data an behavior of the model. Model for this application is representing in follow User, UserSecurity, UserRole, SecurityPrompt, UserCorespondence, UserSocialNetworks, UserEmail, UserPhoto, UserAutobiography, UserLocation, Citiy, Country, Languge, Accont, AccontHistory,AccountGroup, AccountGroupHistory, EventPattern, GroupEvent, GroupMember, GroupMessage, SingleMessage,  SingleMessageStatus, AccountForum, Forum, ForumTopic, ForumMessage.

Data access layer (DAL). This layer offer abstract interface for work with any type data base. This pattern give a chance work with DAO (data-access-object) without matter what kind of storage engine is used and without need for a special way to match this storage engine. All classes which contain word “DAO” provide to work DAL for Social Community application.
It is the following classes:AbstractEntityDAOImpl, UserDAOImpl, UserSecurityDAOImpl, UserRoleDAOImpl, SecurityPromtDAOImpl, UserCorespondenceDAOImpl, UserSocialNetworkDAOImpl, UserEmailDAOImpl, UserPhotoDAOImpl,  UserAutobiographyDAOImpl, UserLocationDAOImpl, CitiyDAOImpl, CountryDAOImpl, LangugeDAOImpl, AccontDAOImpl, AccontHistoryDAOImpl, AccountGroupDAOImpl, AccountGroupHistoryDAOImpl, EventPatternDAOImpl, GroupEventDAOImpl, GroupMemberDAOImpl, GroupMessageDAOImpl, SingleMessageDAOImpl,  SingleMessageStatusDAOImpl, AccountForumDAOImpl, ForumDAOImpl, ForumTopicDAOImpl, ForumMessageDAOImpl UserPhotoSupportDAOImpl. Also each DAO class implement interface.

Service layer. This layer defines the boundary of the application and a set of permitted operations. It encapsulates the business logic of the application and controls the answers in the implementation of operations. All classes which contain word “Service: provide to work service layer for Social Community application. It is the following classes: AbstractEntityServiceImpl, UserServiceImpl, UserSecurityServiceImpl, UserRoleServiceImpl, SecurityPromtServiceImpl, UserCorespondenceServiceImpl, UserSocialNetworkServiceImpl, UserEmailServiceImpl, UserPhotoServiceImpl,  UserAutobiographyServiceImpl, UserLocationServiceImpl, CitiyServiceImpl, CountryServiceImpl, LangugeDAOImpl, AccontDAOImpl, AccontHistoryDAOImpl, AccountGroupServiceImpl, AccountGroupHistoryServiceImpl, EventPatternServiceImpl, GroupEventServiceImpl, GroupMemberServiceImpl, GroupMessageServiceImpl, SingleMessageServiceImpl,  SingleMessageStatusServiceImpl, AccountForumServiceImpl, ForumServiceImpl, ForumTopicServiceImpl, ForumMessageServiceImpl. Also each Service class implement interface. 

Controller. It provides communication between the user and the system: controls user input and uses models and views to implement the necessary response. In application SocialCommunity, define three roles User, Admin. For each role, define separate controller. There are UserController, AdminController. Application have controllers on server side and controller in client side. Application have rich client architecture. This architecture have next advantages:Lower server requirements,Better multimedia performance,Higher server capacity and other. 

### UML Schema.
![]([URL=http://www.picshare.ru/view/7138563/][IMG]http://www.picshare.ru/uploads/160225/lIWgxo2CTT_thumb.jpg[/IMG][/URL])

This uml schema for application constructed using Object Aid Uml Diagram.
[See last actual uml schema](https://drive.google.com/open?id=0B8X-ux0vhiwMSTR6REFHWU4wRnM)

Old uml schema for application Social Community constructed using www.draw.io web resources.
[See detail of old uml schema...](https://www.draw.io/?state=%7B%22ids%22:%5B%220B8X-ux0vhiwMQ2pXMGs5U011TG8%22%5D,%22action%22:%22open%22,%22userId%22:%22107016188724256941642%22%7D#G0B8X-ux0vhiwMQ2pXMGs5U011TG8)


### Technologies.

* For successful communication and work with layers application use Spring Framework (see more https://spring.io). This framework use in all part of application. In application use springframework.orm, springframework.stereotype, springframework.dao and other part spring framework. For work with user roles use spring security framework. Application use IoC container for configuration of application components and life cycle management Java-objects (DI pattern). Application configuration described in the file spring-hiberante-config.xml
* For effective organization and work with ORM application SocialCommunity use Hibernate framework (http://hibernate.org).
* For work with logging application use Log4j (http://logging.apache.org/log4j/2.x). In application Service Station Management System exist, but not use JUL (http://docs.oracle.com/javase/7/docs/api/java/util/logging/package-summary.html) as a part of JDK.
* For test application SocialCommunity use, JUnit tests (see more http://junit.org). All classes, which have word “Test”, contain special methods for testing DAO and Service layer in application (classes).
* Also application use AngularJS Framework(https://www.angularjs.org/)

### Run-Time Environment / Software Contex 

* Spring framework version: 4.0.3
* Hibernate framework version: 4.3.5
* AspectJ version: 1.7.4
* MySQL connector java 5.1.36
* MySQL 5.0
* Java JDK 1.8
* Log4J 4.9
* Checkstyle 2.15
* Maven 2.9
* AngularJS 1.4.7
