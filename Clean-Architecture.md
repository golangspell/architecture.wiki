The Clean Architecture can be considered as an Architecture Guide, built up by Robert Martin
(as known in the Java Community as "Uncle Bob") during his career, containing the main
recommended practices and patterns assembled and including ideas found in other architecture
models like Hexagonal Architecture, Onion Architecture, Screaming Architecture, DCI and
BCE.

The model proposed in Clean Architecture promote application structuring by separating the
business logic similarly to the way we do when we are understanding a new feature, in terms of
use cases, domain entities and the related artifacts. Following correctly this architecture model
it's possible to achieve a clear responsibilities division between the application logic tiers.

In the next image can be observed the model proposed by Robert Martin.

![Clean Architecture](https://github.com/golangspell/architecture/blob/master/img/CleanArchitecture.png?raw=true)

Basically the tiers are separated in successive levels, containing artifacts with different
abstraction levels. Moving from the inner concepts to the outer ones, we are moving from the
business related logic to the tools and frameworks that support them.

A important aspect to note here is that, how it's possible to see looking to the arrows direction,
are only allowed code references from the outer levels to the inner levels. Backwards references
are possible through inversion of control (injection).

A valid package separation to achieve this could be the one following described.

* [root package]
    * config
    * domain
    * usecase
    * controller
    * gateway
        * mongo
        * cassandra
        * elastic
        * kafka
        * eventhub

Packages description:
* **[root package]**: Main package, containing all the inner application packages. 
* **config**: Configuration of the application environment, tools and frameworks.
* **domain**: Contains all the domain entities.
* **usecase**: Contains the classes implementing the use cases the application is supposed to provide.
* **controller**: Contains the (REST) controllers from the application.
* **gateway**: Adapters for the IO mechanisms, like databases, http, filesystem.

Further details can be found here: [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) and in the Clean Architecture Book.