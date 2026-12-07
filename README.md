# Service Discovery

Service Discovery hosts the Eureka registry that discoverable services use to register and locate one another. It is a Java 17 and Spring Boot application in the ecommerce platform's five-repository microservice system.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| Product Catalog | Product/category management, imports, and search | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| User Auth | Registration, login, roles, and user/token operations | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| Notification | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| Payment | Payment initiation and provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| **Service Discovery** (this repository) | Eureka service registry | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

## Application overview

The application enables the Netflix Eureka server with `@EnableEurekaServer`. It runs as a standalone registry: its Eureka client is configured not to fetch a registry or register itself. Eureka clients can register their application names and discover other registered services through this server.

The Product Catalog and User Auth repositories include Eureka client configuration. Start this service before those client applications and point their `eureka.client.service-url.defaultZone` setting to the registry URL for your environment. Notification and Payment have their own integration requirements and are not documented here as Eureka clients.

## Runtime and configuration

- Java 17
- Spring Boot Web and Spring Cloud Netflix Eureka Server
- Default local port: `8761`
- Local Eureka dashboard: [http://localhost:8761](http://localhost:8761)

The registry's name, port, and standalone-server settings are in [`src/main/resources/application.properties`](src/main/resources/application.properties). Configure client service URLs to match the registry address used in your environment.

## Run and test

From the repository root:

```bash
./mvnw spring-boot:run
./mvnw test
```

On Windows, use `mvnw.cmd` in place of `./mvnw`. Start the registry before Eureka client services; this repository does not orchestrate or launch the other applications.

## Related services

- [Product Catalog](https://github.com/KunalKurve/ProductCatalogService_Aug26)
- [User Auth](https://github.com/KunalKurve/UserAuthService_Aug26)
- [Notification](https://github.com/KunalKurve/NotificationService_Aug26)
- [Payment](https://github.com/KunalKurve/PaymentService_Aug26)
