# Nile

A marketplace backend in the style of Amazon, built as a set of Spring Boot microservices. Buyers, sellers and admins each get their own service and their own login; products, carts, orders, reviews and warehouse stock are separate services that find each other through a Eureka discovery server.

I built it in 2020-21, during my Java internship, to learn how a microservice system fits together end to end: service discovery, token-based auth across services, and one data store per service.

## Architecture

```
                         discovery-server (Eureka, :8761)
                                     |
        +----------------------------+----------------------------+
        |                            |                            |
  Authentication               Accounts                     Marketplace
  buyer-authentication         buyer-service                product-service
  seller-authentication        seller-service               shopping-cart-service
  admin-authentication         admin-service                order-service
                                                            review-service
                                                            warehouse-service
                                     |
                       Couchbase (one bucket per domain)
```

- **Service discovery.** Every service registers with Eureka and calls the others by name through a load-balanced `RestTemplate`, so no service holds another's address.
- **Auth per role.** Each role has its own authentication service that issues a JWT at login. A business service receiving a request forwards the token to the matching authentication service and only acts if it comes back valid, so role checks live in one place per role.
- **Data per service.** Each domain owns its Couchbase bucket (`buyer`, `seller`, `admin`, `product`, `shopping-cart`, `order`, `review`, `warehouse`) and reaches other domains only over HTTP.

## Services

| Service | Port | What it does |
|---|---|---|
| `discovery-server` | 8761 | Eureka registry |
| `buyer-authentication-service` | 8081 | Buyer login, JWT issue and validation |
| `seller-authentication-service` | 8082 | Seller login, JWT issue and validation |
| `admin-authentication-service` | 8082 | Admin login, JWT issue and validation |
| `buyer-service` | 8084 | Buyer accounts |
| `seller-service` | 8084 | Seller accounts, with separate update paths for sellers and admins |
| `admin-service` | 8089 | Admin accounts |
| `product-service` | 8087 | Product catalogue, search by name, seller-owned listings |
| `shopping-cart-service` | 8085 | Carts per buyer |
| `order-service` | 8088 | Orders: buyers place and read their own, admins manage all |
| `review-service` | 9000 | Product reviews and seller responses |
| `warehouse-service` | 8090 | Stock per product and location |

`authentication-service` is the first, single-role version of the login service, kept for reference.

## Design documents

- [Class diagram](Nile%20System%20(Class%20Diagram).jpeg)
- [Buyer functionality](Nile%20-%20Buyer%20Functionality.jpeg)
- [Seller functionality](Nile%20-%20Seller%20Functionality.jpeg)
- [Admin functionality](Nile%20-%20Admin%20Functionality.png)

## Tech stack

Java 8, Spring Boot 2.3 / 2.4, Spring Cloud Netflix Eureka, Spring Security with JWT (jjwt), Spring Data Couchbase, Maven, JUnit.

## Running it locally

You need Java 8+ and a local Couchbase Server.

1. In Couchbase, create the buckets listed above and a user the services can connect with. The connection settings are in each service's `CouchbaseConfig` class.
2. Start the registry first:
   ```
   cd discovery-server
   ./mvnw spring-boot:run
   ```
3. Start the authentication services, then the remaining services, the same way from their own folders.
4. Open `http://localhost:8761` to see which services have registered.

Some services share a default port (see the table). To run all of them on one machine, change `server.port` in the `application.properties` of the ones that clash.

## A typical request

1. A buyer posts credentials to `buyer-authentication-service` at `/buyer/authentication` and gets a JWT back.
2. The buyer posts an order to `order-service` at `/orders` with that token in the `Authorization` header.
3. `order-service` asks `buyer-authentication-service` to validate the token and saves the order.
4. When the buyer later reads their orders, `order-service` resolves the buyer from the token through `buyer-service` and returns only that buyer's orders.

## Status and known limitations

This is a learning project and was never deployed. If I were taking it further, these are the first things I would change:

- Passwords are stored without hashing, and the JWT signing key and database credentials are hardcoded. They belong in a password encoder and in external configuration.
- There is no API gateway, so clients call each service directly and every service repeats the token check.
- Services call each other synchronously with no timeouts, retries or circuit breakers.
- Test coverage is thin: mostly context-load tests, with fuller tests only for the buyer and admin services.
- There is no containerisation or CI, and the Spring versions are from 2020.

## Sample data

`Dataset/` holds a 30,000-row sample of product listings published by PromptCloud, used to seed the product catalogue during development. See `Dataset/Dataset Description.txt` for its source.
