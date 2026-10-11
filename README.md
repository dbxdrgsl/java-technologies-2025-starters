# Java Technologies 2025 — Recovered Spring Boot Starters

**Archival coursework collection · October 2025**

This private archive preserves **nine Spring Initializr project snapshots** recovered from ZIP files in the Downloads directory. They represent project configurations and starting points, **not nine completed software projects**.

Each starter includes a Maven build, the generated Spring Boot application class, an application-context test, and the selected dependencies. Most contain no custom domain logic. They are grouped into one repository instead of nine misleading standalone repositories.

## Repository map

| Folder | Original archive | Learning topic / selected dependencies | Recovery assessment |
|---|---|---|---|
| [config-server](starters/config-server) | ConfigServer.zip | Spring Cloud Config Server | Bootstrap only; no actual configuration-serving flow demonstrated |
| [dependency-injector](starters/dependency-injector) | DependInjector.zip | Spring MVC, Actuator, dependency injection | Bootstrap only; no custom injected services |
| [drools-discounts-web-starter](starters/drools-discounts-web-starter) | DroolsDiscounts.zip | Spring Web, Actuator | No Drools rules or discount evaluation |
| [drools-discounts-core-starter](starters/drools-discounts-core-starter) | DroolsDiscounts (1).zip | Core Spring Boot, Lombok | No rule definitions or evaluation logic |
| [order-management-system](starters/order-management-system) | OrderManagementSystem.zip | Spring Web, Actuator, Lombok | No order model, persistence, or endpoints |
| [service-a](starters/service-a) | ServiceA.zip | Spring Cloud Config Client | No business endpoints or communication logic |
| [service-b](starters/service-b) | ServiceB.zip | Spring Cloud Config Client | No business endpoints or communication logic |
| [spring-demo-war](starters/spring-demo-war) | springdemo.zip | Spring Boot application with a Servlet initializer | Generated bootstrap, not a complete servlet exercise |
| [spring-boot-demo](starters/spring-boot-demo) | springboot-demo.zip | Baseline Spring Boot app | Generated bootstrap |

The two DroolsDiscounts files are **different initial configurations**, so both snapshots are preserved. The names are not evidence of completed rule-engine implementations.

## How to study a starter project

1. Open its `pom.xml`: identify the Spring Boot parent, Java version, dependencies, and plugins.
2. Open its `src/main/java/**/**Application.java`: examine `@SpringBootApplication` and Spring's application bootstrap.
3. Open `src/main/resources/application.properties`: compare application names.
4. Open `src/test/java/**/**ApplicationTests.java`: understand what a context-loading test does — and, crucially, what it does **not** test.
5. Add one small feature with an explicit acceptance test before calling the project implemented.

For example, a *real* dependency-injection lesson should define an interface, at least two implementations, a consuming service, a configuration-based selection mechanism, and a test that verifies the injected behavior. Merely adding the `spring-boot-starter` dependency does not demonstrate dependency injection in an application.

## Suggested development sequence

```mermaid
flowchart TD
  A[Spring Boot lifecycle and annotations] --> B[Beans and dependency injection]
  B --> C[External configuration]
  C --> D[Config Server and two config clients]
  B --> E[Business service and CRUD]
  E --> F[Domain rules and Drools]
  C --> G[Environment-aware deployment]
```

This is a **learning roadmap**, not a claim that the recovered code implements these stages.

## Building an individual starter

Enter one directory, verify its configured Java version in `pom.xml`, and use its Maven wrapper or Maven installation:

```bash
cd starters/dependency-injector
./mvnw test
```

The archived starters were generated separately and may target different dependency versions. A successful Spring-context smoke test is not proof that an exercise has been implemented. They should be tested and extended independently.

## Provenance and integrity

[RECOVERY-MANIFEST.md](RECOVERY-MANIFEST.md) records the **original ZIP names, modification dates, file counts, and SHA-256 checksums**. Each ZIP was extracted under a uniquely named folder, retaining its original file contents. Source archives in Downloads remain untouched.

The repository does not include course PDFs or other third-party teaching materials. For completed application code from the same historical period, see the separate **spring-jdbc-user-management** repository.

## Preservation policy

- Keep recovered starter code clearly labeled as **scaffold**.
- Do not silently fill in missing coursework and then claim that it was part of the original 2025 submission.
- Create later implementations in separate commits/branches, with tests and documentation showing what has changed.
- Avoid committing local credentials, build artifacts, IDE metadata, or third-party PDFs.
