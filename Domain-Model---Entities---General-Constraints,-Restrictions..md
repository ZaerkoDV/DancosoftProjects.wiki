###  Domain Model / Entities / General Constraints, Restrictions.

Project describes copperations between account ovners. A Domain Model creates a web of interconnected objects, where each object represents some meaningful individual. Entities schema is carcass for all appication.
Project include next entities: Account, AccountForum, AccountGroup, AccountGroupHistory, AccountHistyry, City,Country, EventPattern, Forum, ForumMessage, ForumTopic, GroupEvent, GroupMember, GroupMessage, Language, SecurityPrompt, SingleMessage, User, UserCorespondence, UserEmail, UserLocation, UserPhoto, UserRole, UserSecurity, UserSocialNettwork.

A persistence entity is java class whose state persisted to a table in relation database (MySQL). Instances of such an entity related to individual rows in the table. Entities associated with next relations: many-to-one, one-to-one. All relation is one way. The web-application use Hibernate one of JPA (Java Persistence API) realization (more see about hibernate http://hibernate.org ) which provides object-relational mapping (ORM) data from data base to java class as POJO object (see more about https://en.wikipedia.org/wiki/Plain_Old_Java_Object).Also for orm use javax.persistence library(https://docs.oracle.com/javaee/7/api/javax/persistence/package-summary.html).

### More about each entities in project.

* Account entity describe user account. This class contain information about accont such as account name, block status(block/unblock).Class Accont have relations (or forigen key which refer on this class): one-to-one with
AccountHistory, one-to-meny with Single Message(for user role), one-to-meny with Single Message(for interlocutor role),one-to-one with User. All communication is one-way.

* AccountGroup entity describe account group. This class contain information about accont group such as group name, view status, group block status. Class AccontGroup have relations (or forigen key which refer on this class): one-to-one with AccountGroupHistory, meny-to-one with Account, one-to-meny with GroupMember. All communication is one-way.

 * AccountForum class use for system functioning. This is technology class.This class contain information about account and correspond forum. Class AccontForum have relations (or forigen key which refer on this class): meny-to-one with Account, meny-to-one with Forum All communication is one-way.

* AccountGroupHistory entity describe user account group. This class contain information about accont group such as date create acount group,date last visit.Class AccontGroupHistory have relations (or forigen key which refer on this class): one-to-one with AccountGroup. All communication is one-way.

* AccountHistory entity describe user account. This class contain information about accont such as date create acount,date last visit.Class AccontHistory have relations (or forigen key which refer on this class): one-to-one with Account. All communication is one-way.

* City entity describe special characteristics and behavior of UserLocation enity.This class contain name city in which user lives. Class City have relations (or forigen key which refer on this class): one-to-one with Country. All communication is one-way.

* Country entity describe special characteristics and behavior of UserLocation enity.This class contain name country in which user lives. 

* EventPattern entity describe event pattern which use in group event. This class contain information about event pattern(special message).Event mean often use message. Class EventPattern have relations (or forigen key which refer on this class): one-to-meny with GroupEvent. All communication is one-way.

* Forum entity describe forum entity. This class contain information about forum such as forum name name, date create forum. Class Forum have relations (or forigen key which refer on this class): one-to-meny with AccountForum (system class), one-to-meny with ForumToppic All communication is one-way.

* ForumMessage entity describe special part of forum. This class contain information about forum message such as forum message, date create forum message and account who create this message. Class ForumMessage have relations (or forigen key which refer on this class): meny-to-one with ForumTopic, meny-to-one with Account(creator message). All communication is
one-way.

* ForumTopic entity describe special part of forum. This class contain information about forum topic such as topic name, date create forum topic and account who create this topic. Class ForumTopic have relations (or forigen key which refer on this class): one-to-meny with ForumMessage, meny-to-one with Account(creator topic), meny-to-one with forum. All communication is one-way.

* GroupEvent entity describe event which send one of group members. This class contain information about event(special message) group such as date when event create, date when event create.Class GroupEvent have relations (or forigen key which refer on this class): meny-to-one with GroupMember and meny-to-one with event pattern. All communication is one-way.

* GroupMember entity describe group member(account) which belong to special account group. This class contain information about accont group such as id account which belog to this group, member status(with respect to the creator of the group).Class Groupmember have relations (or forigen key which refer on this class): meny-to-one with AccountGroup, meny-to-one with Account. All communication is one-way.

* GroupMessage entity describe message which send one of group members. This class contain information about message group such as date when message create, context message.Class GroupMessage have relations (or forigen key which refer on this class): one-to-one with GroupMember. All communication is one-way.

* Language entity describe special characteristics and behavior of UserLocation enity.This class contain information about user location such as language which user use to speak.Here are most popular language. User must have only one language.

* SecurityPrompt entity describe special characteristics and behavior of UserSecurity enity.This class contain information about user security login and password such as user prompt and answer. User mast have prompt and answer. Class UserPrompt have relations (or forigen key which refer on this class): one-to-one with UserSecurity. Allcommunication is one-way.

* SingleMessage entity describe single message which user send to other users. This class contain information about message such as message context,date when message create, id interlocutor, id user. Class SingleMessage have relations (or forigen key which refer on this class): meny-to-one with Account(for interlocutor role), meny-to-one with Account(for User role). All communication is one-way.

* User entity describe base characteristics and behavior of user enity.This class is basic for all user in system (user may not have account but must have information about yoursalfe).This class contain base information about user such as first name, last name, middle name, gender.Class user have relations(or forigen key which refer on this class): one-to-one with account, one-to-one with UserSecurity, one-to-many with UserCorespodence, one-to-one with UserPhoto,one-to-one with UserAutobiography,one-to-one with UserLocation. All communication is one-way.

* UserAutobiography entity describe special characteristics and behavior of User enity.This class contain information about user autobiography such as date birth hobby, short autobiography. Class UserAutobiography have relations (or forigen key which refer on this class): one-to-one with User. All communication is one-way.

* UserCorespodence entity describe special characteristics and behavior of User enity.This class contain information about user corespondence such as status(private or public) email address and social networks address. Class UserCorespodence have relations (or forigen key which refer on this class): meny-to-one with User, one-to-one UserEmail,one-to-one UserSocialNetwork All communication is one-way.

* UserEmail entity describe special characteristics and behavior of UserCorespondence enity.This class contain information about user corespondence such as email address. Class UserEmail have relations (or forigen key which refer on this class): one-to-one with UserCorespondence. All communication is one-way.

* UserLocation entity describe special characteristics and behavior of User enity.This class contain information about user location such as language which user use to speak,city and countrty where he live. Class UserLocation have following (forigen key)fields which refer on this class: one-to-one with User. All communication is one-way. User must have only one location.

 * UserPhoto entity describe special characteristics and behavior of User enity.This class contain information about user photo such as photo name, photo note. PhotoName is uniqual digit name. Class UserPhoto have relations (or forigen key which refer on this class): one-to-one with User. All communication is one-way.

* UserRole entity describe special characteristics and behavior of UserSecurity enity.This class contain information about user such as role in system. User mast have one of roles.There is user or admin Class UserRole have relations (or forigen key which refer on this class): one-to-one with UserSecurity, All communication is one-way.

* UserSecurity entity describe special characteristics and behavior of User enity.This class contain information about user such as login and password. Login and password encrypted with md5 algoritm. Class UserSecurity have relations (or forigen key which refer on this class): one-to-one with User, one-to-one with SecurityPrompt, one-to-one with UserRole. All communication is one-way.

* UserSocialNetwork entity describe special characteristics and behavior of UserCorespondence enity.This class contain information about user corespondence such as skype address and facebook address. Class UserSocialNetwork have relations (or forigen key which refer on this class): one-to-one with UserCorspondence. All communication is one-way.
