## Application Attribute
data that needed within the application layer.
## Application Attribute - 
data that needed within the application layer (for example: VO in UI).
Application Attribute - never use, if you already have an domain value that can be used in application layer without additional application logic.
* no identity (no ID, no equals by ID)
* immutable (if value changed - create new VO)
* encapsulates an application data and behavior upon this data
* transient
* package for application services: org.archcnl.application
* name: mainingfull name, describe what domain data will be represented, for example: Email, Street.