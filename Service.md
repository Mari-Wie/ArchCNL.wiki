## Service
should have methods for operations which does not conceptually belong to any business object (i.e. entity or value object).
## Service - 
communicates aggregate roots, performs complex use cases, cross aggregates transaction. An operation offered as an interface that stands alone in the model, with no encapsulated state.
* package for application services: org.archcnl.application.service
* package for domain services: org.archcnl.domain.service
* name: contains two words: _[Purpose of service][App||Domain][Service]_, for example: ValidationAppService