# Service Discovery

Service Discovery provides the Eureka registry used by the ecommerce platform's discoverable services. It is one of five independently maintained Java/Spring Boot microservices.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| Product Catalog | Product and category management, imports, and search | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| User Auth | User registration, authentication, and session/token handling | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| Notification | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| Payment | Payment initiation and payment-provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| **Service Discovery** (this repository) | Eureka registry for service registration and discovery | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

These are separate repositories; this repository does not provide a top-level launcher or deployment orchestrator.

## This service

This Spring Boot application runs a Netflix Eureka server so Eureka clients can register and discover services. The project targets Java 17. Start the registry before starting any services that are configured to register with it.

## Requirements and configuration

- Java 17

Review [`src/main/resources/application.properties`](src/main/resources/application.properties) for the registry application name, port, and server settings. Ensure client services use the registry URL configured for your environment.

## Run locally

From the repository root:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. Run tests with `./mvnw test`.

## Related services

- [Product Catalog](https://github.com/KunalKurve/ProductCatalogService_Aug26)
- [User Auth](https://github.com/KunalKurve/UserAuthService_Aug26)
- [Notification](https://github.com/KunalKurve/NotificationService_Aug26)
- [Payment](https://github.com/KunalKurve/PaymentService_Aug26)
