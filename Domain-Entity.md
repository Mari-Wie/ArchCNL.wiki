## Domain Entity - 
is a plain object (POJO) that has an identity (ID) and is potentially mutable. Each entity is uniquely identified by an ID rather than by an attribute; therefore, two entities can be considered equal (identifier equality) if both of them have the same ID even though they have different attributes.

## Domain Entity - 
is a rich object representing some business and solution concept. Entity is meaningful to the Domain. 

* has an immutable identification (ID)

* encapsulates data and behaviour upon this data

* can be persisted

* package: org.archcnl.domain

* name: mainingfull name, describe what domain data will be represented, for example: Student.