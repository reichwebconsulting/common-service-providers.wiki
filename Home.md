`reichwebconsulting/common-service-providers` is a library that provides a set of common ServiceProviderInterface implementations that I use repeatedly in my own projects. This library is designed to eliminate boilerplate resource and service initialization code, allow you to build objects via configuration, and move on with life.

# Works With Pimple Containers

This project works with [Pimple Containers](https://pimple.symfony.com/).  We'd love to play nice with other DI containers, but ]PSR-11 explicitly does not cover Service Providers, so we had to choose an implementation and ran with it.

# Returning Resources vs. Returning Factories

In some instances, you will want to build and share a single instance of a class across your project. In these situations, our ServiceProviders return the same instance of the requests service every time you ask for it.

In other instances, you'll want a fresh instance with each request. One example might be a database connection, which you want to use and close immediately, rather than reuse and risk a time-out.  In these instances, a given `ServiceProviderInterface` may return a unique instance each time by utilizing a `factory`. Don't worry: we'll let you know which you're getting in the documentation.

# ServiceProviderInterface

A `ServiceProviderInterface` is a class which is responsible for creating service and resource implementations. These can be just about anything: application configurations, database connections, message queues, *you name it*. This project is all about eliminating the need to write boilerplate ServiceProviderInterfaces or factory methods across projects by providing simple `ServiceProviderInterface` implementations for a variety of common services.

## SendGrid

SendGrid is transactional email service. SendGrid provides a great PHP client that you can require with Composer. We've included `RWC\ServiceProviders\SendGrid` To help you create a client from a configuration with minimal coding required.