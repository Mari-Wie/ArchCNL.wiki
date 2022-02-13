## Domain Value Object (VO)
is **immutable**. They have no identity (ID) like we found in entity. Two value objects can be considered equal if both of them have the same type and the same attributes (applied to all of its attributes). 

## VO
**Domain Value Object** - is immutable. They have no identity (ID) like we found in entity. Two value objects can be considered equal if both of them have the same type and the same attributes (applied to all of its attributes). 
**Domain Value Objects** - are used to describe aspects of the Domain Model.
* no identity (no ID, no equals by ID)
* immutable (if value changed - create new VO)
* encapsulates data and behaviour upon this data
* can be persisted
* package: org.archcnl.domain
* name: mainingfull name, describe what domain data will be represented, for example: Email, Street.