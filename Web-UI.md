# Building Block (BB)
 - is a bunch of concepts and components to structure the application from a business and technical perspectives.

## Name of BB

### 1. Domain Entity

is a plain object that has an identity (ID) and is potentially mutable. Each entity is uniquely identified by an ID rather than by an attribute; therefore, two entities can be considered equal (identifier equality) if both of them have the same ID even though they have different attributes. 

### 2. Domain Value Object (VO)

is immutable. They have no identity (ID) like we found in entity. Two value objects can be considered equal if both of them have the same type and the same attributes (applied to all of its attributes). 

### 3. Repository (Repo)

are used to deal with the storage. Repos have methods for retrieving and storing entities.

### 4. Service

should have methods for operations which does not conceptually belong to any business object (i.e. entity or value object).

### 5. Event

business or technical event (something that happens).

### 6. Application Attribute

data that needed within the application layer.

### 7. Factory

can return aan entity or perhaps a value object.

### 8. Presenter

accepts input and converts it to commands for the model or view. Can know Model and View.

### 9 Model

dynamic data structure, independent of the user interface. Contains data.

### 10 View

representation of information. Main elemnt in the representation layer. Can know Presenter and Model.

### 11 Component

interactive building blocks for creating a user interface. Is a part of the view. Doesn’t know about Presenter.

### 12 Widget

smallest UI building block. Is part of Component or View.